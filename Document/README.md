# Serverless Image Processing with Azure Logic Apps & Shell Scripting

## 🔹 Project Overview

This project automates image processing using Azure Logic Apps and Linux shell scripting. The workflow includes:

- Uploading images to **Azure Blob Storage**.
- A **Logic App** triggers a shell script when a new image is uploaded.
- A **Linux-based script** processes the images (resize, watermark, etc.).
- The processed images are stored in another Blob container.

## 🔹 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Setup](#setup)
3. [Folder Structure](#folder-structure)
4. [How to Use](#how-to-use)
5. [Scripts Overview](#scripts-overview)
6. [API Documentation](#api-documentation)
7. [Contributing](#contributing)
8. [License](#license)
9. [Acknowledgments](#acknowledgments)

## 🔹 Prerequisites

- Azure account with access to Azure Blob Storage and Logic Apps.
- Azure CLI installed and configured.
- Python 3.x installed on your machine.
- Flask library installed.

To install Flask, run:

```bash
pip install flask
🔹 Setup
Step 1: Set Up Azure Blob Storage
Create an Azure Storage Account with two containers:

raw-images → Stores the original images.
processed-images → Stores the processed images.
Create a Storage Account:

bash
Copy
Edit
az storage account create --name myazurestorage --resource-group myResourceGroup --location eastus --sku Standard_LRS
Create Blob Containers:
bash
Copy
Edit
az storage container create --name raw-images --account-name myazurestorage
az storage container create --name processed-images --account-name myazurestorage
Step 2: Deploy a Linux VM (or Use ACI)
Create a Linux VM:
bash
Copy
Edit
az vm create --resource-group myResourceGroup --name ImageProcessorVM --image Ubuntu2204 --admin-username azureuser --generate-ssh-keys
Install Required Packages:
bash
Copy
Edit
sudo apt update && sudo apt install imagemagick -y
If using ACI:

bash
Copy
Edit
az container create --resource-group myResourceGroup --name ImageProcessor --image ubuntu --cpu 1 --memory 1.5 --command-line "/bin/bash"
Step 3: Configure the Project
Clone this repository and navigate to the project directory:

bash
Copy
Edit
git clone <repository-url>
cd serverless-image-processing
🔹 Folder Structure
plaintext
Copy
Edit
📂 serverless-image-processing  
│── 📂 scripts  
│   ├── [process_images.sh](scripts/process_images.sh)       # Shell script for image processing  
│── 📂 api  
│   ├── [app.py](api/app.py)                  # Flask API to trigger processing  
│── 📂 infrastructure  
│   ├── [storage_setup.sh](infrastructure/storage_setup.sh)        # Script to create Azure Blob Storage  
│   ├── [vm_setup.sh](infrastructure/vm_setup.sh)             # Script to create Azure VM  
│── 📂 docs  
│   ├── [README.md](docs/README.md)               # Project documentation  
│   ├── architecture.png        # Architecture diagram (optional)  
│── 📂 samples  
│   ├── [sample.jpg](samples/sample.jpg)              # Sample image for testing  
│── .gitignore                  # Ignore unnecessary files  
│── deploy.json                 # Optional: Azure deployment template  
│── [requirements.txt](requirements.txt)            # Dependencies for the API  
│── LICENSE                     # License file (optional)  
🔹 How to Use
Upload an Image to the raw-images container:
bash
Copy
Edit
az storage blob upload --container-name raw-images --account-name myazurestorage --file samples/sample.jpg
Logic App triggers the HTTP request to run the image processing script.

Processed images will be available in the processed-images container.

🔹 Scripts Overview
process_images.sh: Fetches images from Azure Blob Storage, processes them (resize, watermark), and uploads them back to Blob Storage.
app.py: A simple Flask API that triggers the image processing script when an HTTP request is received.
storage_setup.sh: Sets up Azure Blob Storage with the necessary containers.
vm_setup.sh: Creates an Azure VM to run the image processing scripts.
🔹 API Documentation
Endpoint
POST /run-script
Description
Triggers the process_images.sh script on the server to process the images in the raw-images container.

Example Request
bash
Copy
Edit
curl -X POST http://<your-vm-public-ip>:8080/run-script
🔹 Contributing
Contributions are welcome! Please follow these steps:

Fork the repository.
Create your feature branch (git checkout -b feature/MyFeature).
Commit your changes (git commit -m 'Add some feature').
Push to the branch (git push origin feature/MyFeature).
Open a Pull Request.
🔹 License
This project is licensed under the MIT License. See the LICENSE file for details.

🔹 Acknowledgments
Azure Documentation
Flask Documentation
ImageMagick Documentation
Feel free to reach out if you have any questions or need further assistance! 💖

sql
Copy
Edit

You can copy and paste this structured `README.md` directly into your repository. Let me know if 