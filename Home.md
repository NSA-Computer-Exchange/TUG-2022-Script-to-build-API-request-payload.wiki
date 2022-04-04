Welcome to the NSA Professional Services GitHub repository.
This script is a sample script that reads a Sync.PurchaseOrder BOD and creates an IDM search item API request in json format.

Also included is an ION Script that you can import into your own ION desk scripting application.

Feel free to use and modify the script to suit your needs.

## Instructions to use the script - [createRequest.py](https://github.com/NSA-Computer-Exchange/TUG-2022-Script-to-build-API-request-payload/blob/main/createRequest.py):

1. If you don't already have Python installed, you will need to download and install python from [Python.org](https://www.python.org/downloads/) 
2. You can use the attached **Sync.PurchaseOrder.xml** to test it out.
3. If you choose to use a different BOD, you will want to:
    a. Download a new BOD to the same directory as the script
    b. Change the following in the script to reflect the name of the new file: `def getPO():
        with open("Sync.PurchaseOrder.xml") as INPUT:`
    c: Update

