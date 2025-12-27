pipeline {

	agent any

	stages {
	
		stage("Clean Install"){
			steps{
				sh "npm ci"
			}
		}

		stage("build"){
			steps{
				sh "npm build"
			}
		}

	}

}
