# octra-testnet-guide
My personal Octra testnet setup guide
# Octra Personal Testnet Guide

This guide will walk you through running your own Octra wallet generator and claiming tokens for testing.

---

## 1️⃣ Install Requirements

If you’re running on a VPS (Linux server):
```bash
sudo apt update && sudo apt install -y nodejs npm git
If you’re on Windows or Mac, just install Node.js from:
👉 https://nodejs.org

2️⃣ Clone the Repository
git clone https://github.com/OctraNetwork/wallet-gen.git
cd wallet-gen

3️⃣ Run the Wallet Generator
bun wallet_generator.ts


If you don’t have bun installed:

curl -fsSL https://bun.sh/install | bash

4️⃣ Open the Wallet Generator in Your Browser

Once running, open:

http://localhost:8888


This will give you:

Private Key

Octra Address (starts with oct...)

5️⃣ Save Your Wallet Details

Copy your keys into a file called:

{
  "priv": "your_private_key_here",
  "addr": "octxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "rpc": "https://octra.network"
}


Save it as wallet.json in the same folder.

6️⃣ Claim OCT Tokens

Go to the Octra faucet page.

Enter your oct... address.

Complete CAPTCHA.

Click Claim to receive test tokens.

7️⃣ (Optional) Run as a Validator

Check the validator box on the faucet page.

Upload your config file.

This allows you to participate in block production.

8️⃣ Join the Community

For updates and help:
👉 Octra Telegram Group

Notes:

Keep your private key safe — if you lose it, you lose access to your testnet funds.

This is for testing purposes only, not for real OCT tokens.
