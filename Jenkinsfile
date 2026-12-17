// Jenkinsfile template for Unity 2018.2.21f1 (no Build Profiles).
// Builds the scenes enabled in File > Build Settings for each TARGET with
// Assets/Editor/CommandLineBuild.cs. See "Configuring a Legacy Unity Build Pipeline.docx".
//
// Unity 2018.2 notes:
// - Linux64 builds with Mono only (Linux IL2CPP starts in 2019.3). Win64 IL2CPP only
//   builds on a Windows machine, so on the Linux agent the editor script uses Mono.
// - Agent image modules (UNITY_INSTALLS): 2018.2.21f1:a122f5dc316d:windows-mono
def buildDir(String target, String buildType) {
  def projectPrefix = (env.PROJECT_DIR == '.') ? '' : "${env.PROJECT_DIR}/"
  return "${projectPrefix}Builds/${target}/${buildType}"
}

pipeline {
  agent none
  environment {
    // Folder of the Unity project (the one with Assets and ProjectSettings),
    // relative to the repository root. '.' when the project is at the root.
    PROJECT_DIR = '.'
  }
  options {
    // Declarative otherwise checks out on every stage that allocates an agent,
    // which would sync the project twice in each build cell. Checkout is done
    // explicitly in the Checkout stage instead.
    skipDefaultCheckout()

    // Keep archived artifacts only for the most recent build (Jenkins also always
    // keeps the last successful build's artifacts), but keep the build records,
    // including their console logs with the full Unity output, for the last 5 builds.
    buildDiscarder(logRotator(numToKeepStr: '5', artifactNumToKeepStr: '1'))
  }
  stages {
    stage("Build and test") {
      failFast true
      matrix {
        axes {
          axis {
            // Unity -buildTarget names.
            // Win64 only: the Oculus and SteamVR plugins only run on Windows.
            // No WebGL either: the Oculus SDK in Assets/Oculus (Avatar, LipSync) uses
            // UnityEngine.Microphone, which doesn't exist on WebGL (error CS0103).
            // The webglBuild branch builds WebGL by deleting Assets/Oculus.
            name 'TARGET'
            values 'Win64'
          }
          axis {
            // Add 'Development' to also build development players
            name 'BUILD_TYPE'
            values 'Release'
          }
          axis {
            name 'OS'
            values 'linux'
          }
        }
        // No agent at the matrix level: a matrix cell doesn't claim an
        // executor until the stage below has acquired the license lock.
        stages {
          stage("Licensed build") {
            options {
              // Stage-level options are applied BEFORE the stage's agent is
              // allocated, so cells queue for the lock on the controller
              // without holding an executor.
              lock('unity-license')
            }
            agent {
              label "${OS}"
            }
            stages {
              stage("Checkout") {
                steps {
                  checkout scm
                  // The repo stores binary assets in Git LFS; a plain checkout leaves
                  // pointer files, which Unity can't import. Needs git-lfs on the agent.
                  sh 'git lfs pull'
                }
              }
              stage("Build") {
                steps {
                  // Fail a build that hangs (for example Unity waiting on a dialog or the license
                  // server) after 60 minutes, so it gives back the license lock and the agent.
                  // The timeout is here rather than in this stage's options so the time spent
                  // waiting for the lock doesn't count.
                  timeout(time: 60, unit: 'MINUTES') {
                    // Start from an empty output folder so files from earlier
                    // builds can't end up archived.
                    sh "rm -f 'build-${TARGET}_${BUILD_TYPE}.log'"
                    sh "rm -rf '${buildDir(TARGET, BUILD_TYPE)}'"

                    withCredentials([
                      string(
                        credentialsId: 'unity_license_serial',
                        variable: 'UNITY_LICENSE_SERIAL'
                      ),
                      usernamePassword(
                        credentialsId: 'unity_license_user',
                        usernameVariable: 'UNITY_USER',
                        passwordVariable: 'UNITY_PASSWORD'
                      )
                    ]) {
                      // Output Unity logs to standard output (/dev/stdout), remove the sign-in and
                      // write the result to the log file via tee.
                      // Runs under bash with pipefail so the step fails when Unity fails,
                      // instead of reporting tee's (always successful) exit code.
                      // -projectPath must be absolute: Unity 2017 rejects "-projectPath .".
                      sh '''#!/bin/bash
                      set -eo pipefail
                      # Unity prints its command line, sign-in included, in its log. Jenkins hides the
                      # credentials in the console but not in the archived log file, so replace them
                      # with **** before the log reaches the file.
                      redact_sign_in() {
                        awk 'function hide(line, secret,  out, i) {
                          if (secret == "") return line
                          out = ""
                          while ((i = index(line, secret)) > 0) { out = out substr(line, 1, i - 1) "****"; line = substr(line, i + length(secret)) }
                          return out line
                        }
                        { print hide(hide(hide($0, ENVIRON["UNITY_PASSWORD"]), ENVIRON["UNITY_LICENSE_SERIAL"]), ENVIRON["UNITY_USER"]); fflush() }'
                      }
                      DEV_FLAG=""
                      if [ "$BUILD_TYPE" = "Development" ]; then DEV_FLAG="-devBuild"; fi
                      xvfb-run --auto-servernum --server-args='-screen 0 1024x768x24' dbus-launch \
                      ~/Unity/Hub/Editor/2018.2.21f1/Editor/Unity \
                      -username "$UNITY_USER" \
                      -password "$UNITY_PASSWORD" \
                      -serial "$UNITY_LICENSE_SERIAL" \
                      -batchmode \
                      -nographics \
                      -quit \
                      -projectPath "$PWD/$PROJECT_DIR" \
                      $DEV_FLAG \
                      -buildTarget "$TARGET" \
                      -buildType "$BUILD_TYPE" \
                      -executeMethod CommandLineBuild.Build \
                      -logFile /dev/stdout | redact_sign_in | tee "build-${TARGET}_${BUILD_TYPE}.log"
                      '''
                    }
                  }
                }
                post {
                  always {
                    archiveArtifacts artifacts: "build-${TARGET}_${BUILD_TYPE}.log", allowEmptyArchive: true, fingerprint: true
                  }
                }
              }
              stage("Archive") {
                steps {
                  archiveArtifacts artifacts: "${buildDir(TARGET, BUILD_TYPE)}/**/*", allowEmptyArchive: false, fingerprint: true
                }
              }
            }
            post {
              cleanup {
                // Delete the whole workspace after every build, Unity's Library folder included,
                // so the agents don't run out of disk. cleanWs leaves the @tmp and @script folders
                // next to the workspace, so those are removed too. deleteDir runs on the agent itself,
                // so this works the same on Linux, macOS and Windows. A cleanup problem never fails the build.
                catchError(buildResult: 'SUCCESS', stageResult: 'SUCCESS') {
                  cleanWs(deleteDirs: true, notFailBuild: true)
                  dir("${env.WORKSPACE}@tmp") { deleteDir() }
                  dir("${env.WORKSPACE}@script") { deleteDir() }
                }
              }
            }
          }
        }
      }
    }
  }
}
