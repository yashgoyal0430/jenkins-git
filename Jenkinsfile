pipeline {

	agent any

	tools {
		nodejs 'Node Js'
	}

	stages {
	
		stage("Clean Install"){
			steps{
				sh "npm ci"
			}
		}

		stage("build"){
			steps{
				sh "npm run build"
			}
		}

	}

}
