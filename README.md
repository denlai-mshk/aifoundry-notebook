# Azure AI Foundry Workshop


## 🤖 Overview

A hands-on workshop that guides you through building intelligent apps and AI agents on top of Azure AI Foundry, with fun examples related to health and dietary advice. You will:
- Learn Azure AI Foundry fundamentals
- Set up authentication and project configuration
- Deploy and test AI models
- Build AI agents 

> **Duration**: 30 mins
> **Focus**: Hands-on exercises, interactive notebooks, recognizing SDK.


## 📦 Prerequisites    

Before starting the workshop, ensure you have:

- [Python 3.14](https://www.python.org/downloads/) or higher installed
- An active Azure subscription with access to [Azure AI Foundry](https://ai.azure.com)
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) installed
- [Git](https://git-scm.com/downloads) installed
- [VS Code](https://code.visualstudio.com/), [GitHub Codespaces](https://github.com/features/codespaces), or [Jupyter Notebook](https://jupyter.org/install) environment
- Basic Python programming knowledge

---

## 🚀 Quick Start

1. **Clone the repo**:
   ```bash
   git clone https://github.com/denlai-mshk/aifoundry-notebook.git
   cd aifoundry-notebook
   ```

2. **Install pip in powershell (Optional)**:
   ```bash
   # Windows (PowerShell)   

   # Navigate to a directory where you want to download get-pip.py, e.g., your user folder
   cd $env:USERPROFILE

   # Download get-pip.py from the official source
   Invoke-WebRequest -Uri https://bootstrap.pypa.io/get-pip.py -OutFile get-pip.py

   # Install pip using python
   python get-pip.py

   # (Optional) Remove the installer script after installation
   Remove-Item get-pip.py

   pip --version
   
   ```


3. **Set up Azure AI Foundry**:

   a. **Create Project and Deploy Resources**:
      1. Go to [Azure AI Foundry](https://ai.azure.com)
      2. Create a new AI Hub and Project using the AI Foundry Wizard
      3. Deploy required models:
         - GPT models(gpt-4o) for chat/completion (**set TPM to max** to avoid issues with Agents notebooks)
         - Ensure the model is deployed in `Global-Standard`
      4. Add your user account to the `Azure AI User` role from Azure AI Foundry Management Portal

   b. **Configure Environment Variables**:
      ```bash
      cp .env.example .env
      ```
      Update `.env` with your Azure AI Foundry values:
      - `PROJECT_CONNECTION_STRING`: Your project connection string from Azure ML workspace
      - `MODEL_DEPLOYMENT_NAME`: Your model deployment name
      - `TENANT_ID`: Your tenant ID from Azure portal
      - `SUBSCRIPTION_ID`: Your Azure Subscription

3. **Create & activate a virtual environment in VSC**:
   1. Open the repo folder via VSC
   2. Hold your keyboard *ctrl+shift+p*, pick "Python: Create Environment"
   3. After the Virtual Environment (.venv) is created, type this in the powershell terminal
   ```bash
   .venv\Scripts\activate
   ```
    


4. **Install dependencies**:
   You should do the following pip install in the powershell terminal that you have venv activated
   ```bash
   (.venv) PS C:\Repo\aifoundry-notebook> 
   ```
   
   ```bash
   # Install core Azure AI SDKs and Jupyter requirements
   pip install azure-identity azure-ai-projects azure-ai-inference[opentelemetry] azure-search-documents azure-ai-evaluation azure-monitor-opentelemetry

   # Install Jupyter requirements
   pip install --no-user ipykernel   
   pip install  jupyterlab notebook

   # Register the kernel with Jupyter
   python -m ipykernel install --name=.venv --display-name="Python (.venv)"

   # Install additional requirements (optional - for deploying repo or running mkdocs)
   pip install -r requirements.txt
   ```

   > **Note**: If you encounter kernel errors in VS Code, try:
   > 1. Select kernel: Click "Select Kernel" > "Python Environments" > "Python (.venv)"
   > 2. If kernel is not listed, run `python -m ipykernel install --name=.venv` again, or use the "Create New Kernel" wizard in VS Code to create a new Python environment
   > 3. Reload VS Code if needed

6. **Choose your notebook environment**:

   **VS Code**
   - Install [VS Code Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
   - Install either:
     - [Jupyter extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) for .ipynb files
     - [Polyglot Notebooks extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.dotnet-interactive-vscode) for .dib files
   - Open any notebook and select your Python kernel (.venv)





7. **Follow the Learning Path**:
   - `1-authentication.ipynb`: Set up your Azure credentials
   - `2-environment_setup.ipynb`: Configure your environment
   - `3-basic-chat-completion.ipynb`: Learn basic chat operations
   - `4-agent-chat-completion.ipynb`: Learn Agent chat operations
       
---

