# Veracross JAMF Integration
This project is the start of a collection of scripts to integrate Veracross with JAMF.  

# Create and Update Classes from Veracross to JAMF

1) Create a file in the same folder as project named creds.py .  See creds_example.py 
2) Install python requirements using `pip install -r requirements.txt`
3) Edit settings.py to target the classes you want to skip.
4) Run `python sync_classes.py`
