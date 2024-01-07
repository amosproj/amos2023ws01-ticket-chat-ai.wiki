# Production

## Initial Setup

1. **Install Podman Desktop**:
   * Go to [podman.io](https://podman.io) and download the app
   * Open Podman Desktop and start the Podman Machine (Hint: click the button in the middle)
   * Navigate to **Settings -> Resources -> Compose** and configure Podman Compose (Hint: simply clicking through the steps)
   * Optional: Update Podman Desktop and/or Podman to the latest version

2. **Download and configure the Project**:
   * Go to [github.com](https://github.com/amosproj/amos2023ws01-ticket-chat-ai/releases) and download the latest release
   * Unzip the project folder and place it somewhere on your machine
   * Navigate to **Backend** and copy the file **.env_example** and paste it in the same folder named as **.env_prod**
   * Open the file **.env_prod** and replace the variable values as follows:
      ```properties
      TEST_STAGE=prod
      PASSWORD={{correct email password}}
      MONGODB_URL=mongodb://mongo:27017/
      ```

## Build and Run the TalkTix Apps

1. **Build and start the containers**: open a shell in the project`s root folder (e.g., Terminal, Powershell, Bash, etc.) and execute:
   ```bash
   sh start_containers.sh
   ```

2. **Use the apps**: go to the [User Documentation](https://github.com/amosproj/amos2023ws01-ticket-chat-ai/wiki/User-Documentation)

3. **Stop the containers and clean up**: open a shell in the project`s root folder (e.g., Terminal, Powershell, Bash, etc.) and execute:
   ```bash
   sh stop_containers.sh
   ```

# Development

## Initial Setup

**Clone the Repository**:

   ```bash
   git clone git@github.com:amosproj/amos2023ws01-ticket-chat-ai.git
   ```

## Build and Deploy the Backend

### Setup 

1. **Install Python**: go to [python.org](https://wiki.python.org/moin/BeginnersGuide/Download)

2. **Install MongoDB Community Server**: go
   to [mongodb.com](https://www.mongodb.com/docs/manual/administration/install-community/)

3. **Navigate to Backend**:

    ```bash
    cd amos2023ws01-ticket-chat-ai/Backend
    ```

4. **Install the Dependencies:**

    ```bash
    pip install -r requirements.txt
    ```

5. **Set the Email Account Data:**

   - Navigate into `./backend` directory. Rename .env_example to .env and set your Email Password inside the .env
   - Open the config.ini and set your Email Account Name, IMAP- and SMTP Server

### Running and Testing the Project

1. **Start Database**:
    - Mac:
       ```bash
       brew services start mongodb-community@7.0
       ```
    - Windows:
      ```bash
      elevate -w net start MongoDB
      ```
      Alternative:
      1. Add the path to `mongod.exe` to the environment variables in order to use it globally.
      2. Create a storage directory at any location, for example, `...\data\db`, if you have not already done so.
      3. Run `mongod` with path to storage location for example:
         ```bash
         mongod --dbpath E:\workspace\Uni\ws23-24\AMOS\data\db
         ```
    - Linux:
      ```bash
      sudo systemctl start mongod
      ```

2. **Start the Backend API**:

    ```bash
    uvicorn app.main:app --reload
    ```

3. **Use the endpoints**: 
   go to [SwaggerUI](http://localhost:8000/docs) **OR** try [Postman](https://www.postman.com/downloads/) with the base URL `http://localhost:8000/api/v1` + router path

4. **Run the tests**:

    ```bash
    pytest test/
    ```

### Run Test Model

1. Navigate into `./backend/app/models/t5` directory.

2. Train the model by running the following command:

   ```bash
   python train_t5_model.py
   ```

3. Test the trained model by running the following command:

   ```bash
   python use_trained_t5_model.py
   ```

4. Test the untrained T5 model by running the following command:

   ```bash
   python train_t5_model.py
   ```

### Run the Email Proxy

1. Start Backend API
2. Navigate to `app/email` and run:
   ```bash
    python main.py
   ```
## Build and Deploy the Frontend

### Setup

1. **Install newest Version of Node.js**: go to [nodejs.org](https://nodejs.org/en/learn/getting-started/how-to-install-nodejs) or on Linux:

   ```bash
   sudo apt install npm
   ```
   ```bash
   nmp install -g n
   ```
   ```bash
   n lts
   ```

2. **Navigate to Frontend**:

   ```bash
   cd amos2023ws01-ticket-chat-ai/Frontend
   ```

3. **Install Angular CLI** (Optional but recommended):

    ```bash
    npm install -g @angular/cli
    ```

4. **Install the Dependencies:**

    ```bash
    npm install
    ```

### Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

### Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

### Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.

