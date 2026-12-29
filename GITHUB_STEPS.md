# Publish on GitHub (easy way, no command line)
1. Sign in at github.com, click New repository, name it TRADE-iot-nids, choose Public (or Private first).
2. Do not tick "Add README" or "Add license" (they already exist here).
3. Click "uploading an existing file", drag in everything from this folder, then Commit changes.

# Command-line way
git init && git add . && git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/TRADE-iot-nids.git
git push -u origin main
