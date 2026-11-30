pipeline {
			agent {
					label {
							label 'built-in'
							customWorkspace '/mnt/deploy'
						}
			}
			
			triggers {
						githubPush()
			}
			
			stages {
				
				stage ('git-clone') {
						
						steps {
								git branch: '2026Q3',
									url: 'https://github.com/ash-1405/Repo-2026Q3.git'
						}
				}
				
				stage ('deploy') {
						
						steps {
							sh 'cp index.html /var/www/html'
							sh 'chmod -R 777 /var/www/html'
						}
				}
			}
}
