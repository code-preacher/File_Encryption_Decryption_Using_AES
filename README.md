# File Encryption and Decryption Using AES

A PHP/MySQL web app that encrypts and decrypts files with AES (Rijndael).

## Features

- Encrypt a file with a password and get an `.aes` file
- Decrypt with the same password
- Admin panel with user list and login session log

## Built with

- PHP
- MySQL (MySQLi)
- OpenSSL
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/File_Encryption_Decryption_Using_AES.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `user/extract_here.zip`.
4. Create a MySQL database named `encrypt_decrypt_aes` and import `sql/encrypt_decrypt_aes.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/File_Encryption_Decryption_Using_AES/`.

## Database tables

`login`, `session_log`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `library/` | Helper functions |
| `sql/` | Database file |
| `user/` | User pages |

## Notes

- Encryption uses OpenSSL `AES-128-CBC`.
