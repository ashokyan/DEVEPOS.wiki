#Downloading the terraform in ubuntu machine****
````
sudo apt update && sudo apt upgrade -y  
sudo apt install -y gnupg software-properties-common curl  
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg  
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee   /etc/apt/sources.list.d/hashicorp.list  
sudo apt update  
sudo apt install unzip curl -y  
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"  
unzip awscliv2.zip  
sudo ./aws/install  
aws --version  
aws configure  
````
