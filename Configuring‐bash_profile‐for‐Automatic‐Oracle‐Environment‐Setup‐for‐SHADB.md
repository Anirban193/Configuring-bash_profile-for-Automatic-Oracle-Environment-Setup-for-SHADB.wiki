**# This will permanently solve the need to execute:**
**# . oraenv** **# and then type: shadb**
**# every time we log in as the oracle OS user.**

**# Step 1 — Login as Oracle OS user**
**## su - oracle**
<img width="1262" height="105" alt="image" src="https://github.com/user-attachments/assets/c10d87a0-74d1-491c-a5ca-c6f3396f67ca" />

**# Step 2 — Going to Oracle user's home directory:**
<img width="1275" height="116" alt="image" src="https://github.com/user-attachments/assets/4b25f332-aaa8-43fb-9bbf-ee8969a3f705" />

**# Step 3 — Checking whether .bash_profile already exists:**
<img width="1281" height="188" alt="image" src="https://github.com/user-attachments/assets/106d836a-2c67-4f73-a7e5-1f58e66d8b7b" />
**## Before changing it, taking a backup:**
<img width="1303" height="132" alt="image" src="https://github.com/user-attachments/assets/0f5459bd-5ca5-43e5-9c1f-595b1a41d99a" />

**# Step 4 — Editing the .bash_profile:**
<img width="1250" height="70" alt="image" src="https://github.com/user-attachments/assets/6f3659b3-ad23-46df-968c-e1b6d5312888" />
<img width="1272" height="422" alt="image" src="https://github.com/user-attachments/assets/8433f921-5ae4-4a52-8e1f-795e1c730fef" />

**# Step 5 — Activating the new profile without logging out:**
<img width="1302" height="69" alt="image" src="https://github.com/user-attachments/assets/12e48dae-02e1-42a9-bc1c-d8d3541df566" />

**# Step 6 — Verifying the ORACLE_SID:**
<img width="1287" height="115" alt="image" src="https://github.com/user-attachments/assets/68c734e3-e7ce-4990-b414-6a1c98fb951e" />

**# Step 7 — Verifying the ORACLE_BASE:**
<img width="1259" height="76" alt="image" src="https://github.com/user-attachments/assets/70895600-4d54-4d5b-8a61-ccf690ef795d" />

**# Step 8 — Verifying the ORACLE_HOME:**
<img width="1281" height="97" alt="image" src="https://github.com/user-attachments/assets/4c2f837f-91e5-41ad-a9d2-7e1ce19e30fb" />

**# Step 9 — Verifyinf the PATH:**
<img width="1313" height="109" alt="image" src="https://github.com/user-attachments/assets/6c1a5399-549a-44ac-9c0d-94b30a8fb868" />
<img width="1268" height="81" alt="image" src="https://github.com/user-attachments/assets/374caa80-48e6-475c-b27f-ec3ac8d2a4a0" />

**# Step 10 — Testing the SQL*Plus:**
<img width="1288" height="295" alt="image" src="https://github.com/user-attachments/assets/da5ada0c-19c2-4e4a-b859-0bb7f3098a76" />
**## Verifying the connection to the instance:**
<img width="1257" height="229" alt="image" src="https://github.com/user-attachments/assets/d07895d9-7f9a-4f06-97d1-7eb30b58f9b0" />
<img width="1221" height="206" alt="image" src="https://github.com/user-attachments/assets/fbb9bfd1-e6f7-4d07-9e47-3afe3a6a7a7e" />

**# Step 11 — Performing the final test exactly to verify whether the bash_profile has been configured properly or not and whether it is properly working or not:**
<img width="1313" height="329" alt="image" src="https://github.com/user-attachments/assets/89675043-5252-496f-a019-8ab136a56d7b" />
<img width="1308" height="139" alt="image" src="https://github.com/user-attachments/assets/ec739c08-4337-4cad-950a-e89e92857c6d" />
<img width="1300" height="500" alt="image" src="https://github.com/user-attachments/assets/4860ab3d-edb0-47a1-a71a-f7c4844798a2" />
<img width="1297" height="389" alt="image" src="https://github.com/user-attachments/assets/5ba0abe5-af6d-42c6-9933-f8e12ba1afed" />

**# SO WE HAVE SUCCESSFULLY CONFIGURED A BASH PROFILE FOR SHADB SOLVING THE ISSUE OF SETTING THE ENVIRONMEMT EACH TIME WE WANT TO LOGIN TO SHADB:**




