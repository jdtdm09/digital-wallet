# Digital Wallet

A mobile wallet for receiving, storing and presenting **Verifiable Credentials**, built as a Self-Sovereign Identity (SSI) prototype on **EBSI** (European Blockchain Services Infrastructure).

> [!NOTE]
> This repository is a showcase only. The source code is kept in a separate private repository, as the project was developed during an internship with DAX Ledger.

## What it does

- Receives credentials issued by a web portal, by scanning a QR code
- Stores and manages credentials on the phone, with search and filters
- Presents credentials to a verifier, letting the user choose which fields to share

## Demo



https://github.com/user-attachments/assets/6114e344-6076-41c2-ae7a-5b970cedad9f





## Screenshots

<img src="screenshots/01-welcome.jpg" alt="Welcome screen" width="180"> <img src="screenshots/02-create-wallet.jpg" alt="Creating a wallet" width="180"> <img src="screenshots/03-credentials.jpg" alt="List of credentials" width="180"> <img src="screenshots/04-search.jpg" alt="Searching credentials" width="180">

<img src="screenshots/05-filter.jpg" alt="Filtering by type" width="180"> <img src="screenshots/06-credential-details.jpg" alt="Credential details" width="180"> <img src="screenshots/07-settings.jpg" alt="Settings" width="180">

## How it fits together

| Part | Role | Built with |
| --- | --- | --- |
| Mobile app | Holds and presents the credentials | React Native (Expo), TypeScript |
| Web portal | Authentication, issuance and verification screens | Angular 13, RxJS |
| API | Issues and verifies credentials | Node.js |

## About the project

Curricular internship of the BSc in Software Engineering at ESTG, Politécnico do Porto, carried out with DAX Ledger (February to July 2025).
