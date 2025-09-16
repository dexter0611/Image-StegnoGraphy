# Image Steganography with Blockchain Security

This project is a Tkinter-based desktop application that allows you to hide (encode) and reveal (decode) text inside images using steganography and encryption. It adds a unique layer of security and transparency by integrating a blockchain-like structure to track and verify hidden data.

## Features
Password Protection – Only authorized users can access the application  
Text Encoding & Decoding – Hide secret messages inside PNG/JPEG images  
AES Encryption with PBKDF2 & Fernet – Strong encryption for hidden data  
Blockchain Integration – Generates a new block for each hidden message, stores message hashes with links to previous blocks, ensures tamper-proof storage and traceability  
User-Friendly GUI – Built with Tkinter for easy interaction  
Data Integrity Verification – SHA-256 hashing secures encrypted data  

## Technologies Used
Python 3  
Tkinter – GUI framework  
PIL (Pillow) – Image processing  
Cryptography (Fernet, PBKDF2, SHA-256) – Encryption and hashing  
Blockchain (custom lightweight implementation) – Secure history tracking  

## Project Structure
