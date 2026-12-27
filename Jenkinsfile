pipeline{
    agent any
    stages{
             stage('install tools'){
             steps{
            sh "sudo apt update" 
            sh "sudo apt install nodejs npm nginx -y"
        echo "nodejs, npm, and nginx installed successfully"
             }
    }
       

             stage('install dependencies'){
                steps{
            sh "npm install"
            echo "dependencies installed successfully"
                }
            }
             

        stage('build'){
            steps{
            sh "npm run build"
            echo "build completed successfully"
            }
            }

         stage('deploy'){
            steps{
            sh "sudo cp -r dist/* /var/www/html/"
            sh "sudo systemctl restart nginx"
            echo "deployment completed successfully"
            }    
        }
}        
           
}