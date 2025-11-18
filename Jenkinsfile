@Library('jenkins-shared-library') _

def configMap = [
    project : "roboshop",
    component : "shipping"
] 

if(! env.BRANCH_NAME.equalsIgnoreCase("main")){
    javaEksPipeline(configMap)
}
else{
    echo "Please proceed with Prod"
}