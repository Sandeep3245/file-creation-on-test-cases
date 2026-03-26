pipeline {
    agent any

    stages {

        // STAGE 1: Checkout code from GitHub
        stage('Checkout Code') {
            steps {
                git url: 'https://github.com/Sandeep3245/file-creation-on-test-cases.git', branch: 'main'
            }
        }

        // STAGE 2: Generate folders and CSV files
        stage('Generate Test Case Folders') {
            steps {
                powershell '''
                Write-Host "Checking required files..."

                if (!(Test-Path "test_cases.txt") -or !(Test-Path "__title__.csv")) {
                    Write-Host "Error: Required files not found!"
                    Get-ChildItem
                    exit 1
                }

                Write-Host "Starting processing..."

                $testCases = Get-Content "test_cases.txt"
                $template = Get-Content "__title__.csv" -Raw

                foreach ($originalName in $testCases) {

                    # Skip empty lines
                    if ([string]::IsNullOrWhiteSpace($originalName)) {
                        continue
                    }

                    # Remove carriage return
                    $originalName = $originalName.Trim()

                    # Replace special characters with _
                    $folderName = $originalName -replace '[^a-zA-Z0-9]', '_'

                    # Remove multiple underscores
                    $folderName = $folderName -replace '_+', '_'

                    # Remove starting/ending underscore
                    $folderName = $folderName.Trim('_')

                    # Create folder
                    New-Item -ItemType Directory -Path $folderName -Force | Out-Null

                    # Replace __title__ in template
                    $newContent = $template -replace "__title__", $originalName

                    # Create CSV file
                    $filePath = "$folderName\\$folderName.csv"
                    Set-Content -Path $filePath -Value $newContent

                    Write-Host "Created: $filePath"
                }

                Write-Host "All folders and files generated successfully!"
                '''
            }
        }

        // STAGE 3: Archive files
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: '**/*.csv', excludes: '__title__.csv'
            }
        }
    }
}