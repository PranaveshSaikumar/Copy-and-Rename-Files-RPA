# Copy and Rename Files

### Name: Pranavesh Saikumar
### Regno: 212223040149
### Date: 26-09-25

## Aim:
To Copy all files from a source folder to a destination folder and rename them by appending a timestamp to the file names.

## Procedure:
Step 1: Use “Assign” activity to get all files: files = Directory.GetFiles("SourceFolderPath")

Step 2: Use “For Each” activity to iterate through files (TypeArgument: String)

Step 3: Inside For Each, use “Assign” activity to create timestamped name:
destFile = Path.Combine("DestinationFolderPath", Path.GetFileNameWithoutExtension(file) + "_" + Now.ToString("yyyyMMdd") + Path.GetExtension(file))

Step 4: Use “Copy File” activity to copy: From = file , To = destFile

## Workflow:

<img width="1120" height="936" alt="image" src="https://github.com/user-attachments/assets/08a937d2-c337-4c40-8dac-d567155febcc" />

<img width="797" height="417" alt="image" src="https://github.com/user-attachments/assets/48aef5e4-1a51-4fb1-a5e2-a54775d96293" />

## Output:

<img width="1027" height="368" alt="image" src="https://github.com/user-attachments/assets/94c84099-1249-4368-a2e8-214827514ce8" />

<img width="1242" height="362" alt="image" src="https://github.com/user-attachments/assets/d7828320-846b-4a80-8bff-8e0594fda71c" />

## Result:
Thus, all files from a source folder to a destination folder and rename them by appending a timestamp to the file names is created successfully.
