## Clone the repository in your local

## Running the app

cd to the directory

![Screenshot 2025-04-23 at 10 33 55 PM](https://github.com/user-attachments/assets/c14aaf9e-0007-4fd5-83fa-dee3b814a895)

use command "dotnet run"

Then, you will see the following screen with 9 options

![Screenshot 2025-04-23 at 10 35 46 PM](https://github.com/user-attachments/assets/fb8fe68a-e4d1-4555-bb22-5caae1540615)

## Testing the app

cd to the directory

![Screenshot 2025-04-23 at 10 38 56 PM](https://github.com/user-attachments/assets/b26f31d4-11ec-434e-885c-b1102bbc2bb8)

use command "dotnet test"

## Developing the app

As this repo does not allow direct commits to the main branch. If you wish to make changes in your development environment, please follow this steps:

* Create a branch to change the code
* Run the tests following the directions above
* Commit to git and push your branch
* Create a pull request

## Making a Release
From the solution directory:
* use command "dotnet publish"
* zip -r GardeningProject.zip * to create the zip file of the executables
* Create the new release in GitHub with another version number and your own notes
