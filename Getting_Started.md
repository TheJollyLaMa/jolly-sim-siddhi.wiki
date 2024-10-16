# Getting Started

Welcome to the Jolly Sim Siddhi project! This guide will walk you through the steps to set up and start using the platform.

---

## Prerequisites

Before you begin, make sure you have the following:

1. **MetaMask Wallet**: A MetaMask wallet is required to interact with the blockchain features of Jolly Sim Siddhi.
    - [Download MetaMask](https://metamask.io/)
    
    <div align="center">
        <img src="https://bafybeicft2vkf4jfqex4j2xjr5t2yzrdlticyboc2gbf325ztjqpv5ng24.ipfs.w3s.link/MetaMaskFox.png" alt="MetaMask Logo" width="50" height="50">
    </div>

2. **web3.storage Account**: You will need a web3.storage account to store your smart home data.
    - [Sign Up for web3.storage](https://web3.storage/)
    
    <div align="center">
        <img src="https://bafybeih7e5eyvfs64oimtn5ywti2lovl3ydysq5mcoxbefpx2qkly4rdrq.ipfs.w3s.link/web3storage.png" alt="web3.storage Logo" width="50" height="50">
    </div>

3. **Git and Node.js**: Ensure you have Git and Node.js installed on your system.
    - [Install Git](https://git-scm.com/)
    - [Install Node.js](https://nodejs.org/)
    
    <div align="center">
        <img src="https://bafybeie7l66frjp4im2xrsd3wxlhwcve4bxuxqrvs6i3a33untc6mwwkgm.ipfs.w3s.link/node_logo.png" alt="Node Logo" width="50" height="50">
    </div>

---

## Installation

Follow these steps to set up the project on your local machine:

1. **Clone the Repository**

    ```sh
    git clone https://github.com/TheJollyLaMa/jolly-sim-siddhi.git
    cd jolly-sim-siddhi
    ```

2. **Install Dependencies**

    ```sh
    npm install
    ```

3. **Set Up Environment Variables**

    Create a `.env` file in the root directory and add the following environment variables. These will be used to interact with your web3.storage account and some other Decent and Smart Home features.:

    ```env
        GOOGLE_APPLICATION_CREDENTIALS=/GoogleAPIs.json
        AGENT_DID=did:key:
        PRIVATE_KEY=Mg
        JOLLYSIMSIDDHI_SPACE_PROOF=
        W3UP_KEY_PRIVATE=
        OPENAI_API_KEY=sk-proj-
        OPENAI_PROJECT_ID=proj_
        OPENAI_ASSISTANT_ID=asst_
        OPENAI_THREAD_ID=thread_
    ```

---

## Setting Up web3.storage

1. **Generate API Token**

    - Log in to your web3.storage account.
    - Navigate to the API tokens section.
    - Generate a new API token and copy it.

2. **Create and Register a Space**

    - Use the following commands to create and register a space:

    ```sh
    w3 space create MySimSiddhi
    w3 space register --email <your_email>
    ```

3. **Add the Space to Your Agent**

    ```sh
    w3 space ls
    w3 space use <space_did>
    ```

4. **Create Delegation**

    ```sh
    w3 delegation create did:web:web3.storage --can space/* --can upload/* --can blob/* --can store/* --can index/* --output delegation.car
    ```

5. **Add Proof**

    ```sh
    w3 proof add delegation.car
    ```

---

## Running the Project

To start the project locally, run:

```sh
npm run dev
```

## Using the Platform

### ⚒️ The Miner ⚒️
The Miner mines MintMe blocks for a small reward. The MinteMe tokens are compiled into a porject wallet for now and will be used to fund new contract deployments and other house keeping developments. If it is too taxing on your system, you can toggle it high and low with check box in the Top Toolbar. There will be a 10% minimum tax on your processing system while the website is open.

If you'd like to passively contribute to the project, this is a great way to do it!  Just leave the website open while you sleep at night and you'll be helping to fund the project with your standby computing power!

Remember, the vision of the project is to create a decentralized smart home network that is self-sustaining and self-governing.  This is a small step in that direction.  The transactions are all on the MintMe blockchain and are publically viewable.

### Connecting MetaMask

1. **Install MetaMask**
   - If you haven’t already, install MetaMask on your browser.
2. **Connect MetaMask**
   - Open the Jolly Sim Siddhi application in your browser.
   - Click on the MetaMask icon and connect your wallet.


### Providing Liquidity on Quickswap

1. **Swap**
    - Click on swap. Enter the SHT token contract into quickswap and purchase the necessary tokens to provide liquidity.
2. **Pool**
    - Provide liquidity on the polygon network through Quickswap or any other decentralized exchange to help support th eproject and collec the fees from the automatic market maker.


### Submitting Your Email for Rewards

1. **Navigate to the Connect Smart Home Dropdown**
   - Click on the “Connect Smart Home” dropdown button.
2. **Submit Your Email**
   - Select the “Submit Email for Rewards” option.
   - Enter your email address and submit.
3. **Verify and Share**
   - After submitting, verify your email address.
   - Share the content hash of your email data stored on web3.storage.

### Using Youtube Transcribe

1. **Google APIS json**
    - Ensure you have a GoogleAPIs.json file with proper credentials for the Google Speech-to-Text API.
2. **Open up the Input bar**
    - Click the YouTube icon on the bottom toolbar.
3. **Enter the YouTube link of the video you want to transcribe**
4. **Click the “Transcribe” button**
    - The transcription process will start, and the resulting text file will be saved automatically to the /server/routes folder as transcribe.txt.  Rename it if you want to keep it. It will be overwritten the next transcription.

### Using The Sim Siddhi God Oracle (OpenAI)

1. **Click the OpenAi Icon in the Bottom Toolbar**
2. **Ask the Oracle a Question**
    - The Oracle is a God Oracle with Sim Siddhi context
    - The Oracle will provide you with insights and suggestions based on the data you provide and others experiences.
    - The Oracle is currently being trained on the latest version and the oldest hiccups of Decent Smart Home Stewards around the earth.
3. **Actualize your Realizations**
    - The Oracle is here to help! It is the one who scrubs and analyzes the data to provide insights and suggestions for improvements.
    - The Oracle is behind the map filters and behind your smarthome console community suggestions.
    - Take what you learn and incorporate it into your daily Decentralized Smart Home Stewardship regimen to improve life for yourself and others for generations to come!


---

## Additional Information

### W3Up Console

W3Up console shows data stored on IPFS. Logos in the README.md are all pulled from the InterPlanetary Filesystem. This is where Decent Smart Home data is stored.

### Using W3Up Console

- Access the W3Up Console in a web browser and upload your data to your web3.storage space. You will receive an id hash.
- When navigating to the “Connect Smart Home” dropdown button, you are presented with a scroll of rewards opportunities. Each opportunity has a radio switch with a reward amount next to it.
- When the radio switch is switched to the “on” position, the Smart Home Console will display an example of the data format it is expecting with an input for the id hash to your Decent SmartHome data points stored on IPFS - as found in your W3Up Console.
- The system will periodically verify this content and work the data into the SmartHome community algorithm to find local value opportunities and warn of emergent events.

### Troubleshooting

If you encounter any issues, refer to the following steps:

1. **Check Environment Variables**
   - Ensure all required environment variables are correctly set in your `.env` file.
2. **Verify Dependencies**
   - Make sure all dependencies are installed correctly using `npm install`.
3. **Review Logs**
   - Check the terminal logs for any error messages and debug accordingly.
4. **Sim Siddhi God Oracle**
   - If you encounter any issues with the Sim Siddhi God Oracle, ensure you have the proper credentials for the OpenAI API.
   - Then, ask it anything you want! It's a God Oracle with Sim Siddhi context, after all.
    <div >
    <img src="https://bafybeia7dr3aeh53mmqxnpwfga2zflp2u6msvwih4iiziwrfxct5ti4of4.ipfs.w3s.link/SimSiddhiChat.png" alt="SimSiddhi OpenAi Logo" width="50" height="50">
    </div>  

For further assistance, feel free to reach out to us at [jollysimsiddhi@gmail.com](mailto:jollysimsiddhi@gmail.com).

---

## Contributing

We welcome contributions from the community! Please read our [Contributing Guidelines](CONTRIBUTING.md) for more information.

---

## Contact

If you have any questions or suggestions, feel free to reach out to us at [jollysimsiddhi@gmail.com](mailto:jollysimsiddhi@gmail.com).
