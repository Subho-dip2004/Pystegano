PyStegano 🔐
Image Steganography Toolkit
PyStegano is a Python-based image steganography project that allows users to hide secret text messages inside images and later extract those messages.
The project uses Least Significant Bit (LSB) encoding to store the binary representation of a message inside the RGB values of an image.
Educational note: This project demonstrates steganography, not strong encryption. For sensitive information, encryption should be used before hiding the message.
✨ Features
Hide text messages inside images
Extract hidden messages
LSB-based steganography
Supports PNG and BMP images
Supports UTF-8 text
Supports Bengali, Hindi and other Unicode characters
Checks image capacity before encoding
Original images are not modified
Simple command-line interface
Error handling and input validation
🛠️ Technologies Used
Python 3
Pillow (PIL)
Image Processing
Binary/Bitwise Operations
File Handling

PyStegano/
│
├── steganography.py
├── README.md
├── requirements.txt
├── .gitignore
└── sample/
    └── README.txt
