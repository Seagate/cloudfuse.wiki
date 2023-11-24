Releases to GitHub are generated using goreleaser. Currently, because we are unable to cross compile the GUI, we require running goreleaser directly on a machine as GUI creation cannot be automated for all deployments.

Here are the steps for a GitHub release.

1. Install Go Releaser on the Linux machine you would like to publish to GitHub on.
```
go install github.com/goreleaser/goreleaser@latest
```

2. Run the following steps on a Windows and Linux machine to generate the GUI.  
  a. In the "gui" directory run the following script. This will compile the GUI and generate a directory called "cloudfuseGUI" for the current operating system.  
  `./create_gui.sh`  
  Note: besides pyside6 and pyyaml, this script requires pyinstaller, which can be installed using pip:  
  `pip install pyinstaller`  
  b. Copy the directory to "./gui/dist/" on the machine you will publish from.  
  c. Rename the directory "cloudfuseGUI_{OS}" where {OS} should be either `Linux` or `Windows`.

3. Create a tag for this release version in git. Use `git tag` and then the version number. For example, `git tag v1.2.1`.

4. Generate a GITHUB_TOKEN. You can generate one at https://github.com/settings/tokens. Then you can run `export GITHUB_TOKEN={YOUR_TOKEN}` to export the token.

5. Now you are ready to release. In the terminal run the following. It will create a new release on GitHub.
```
goreleaser release --clean
```

## Windows Executable
To build the Windows executable, you need to install Inno Setup. This is a free installer available for commercial use for Windows by Jordan Russell and Martijn Laan. It only runs on Windows and can be downloaded [here](https://jrsoftware.org/isdl.php).

Simply run the installer and open the `./build/windows_installer_build.iss` file and then run the compiler. You will get the Windows installer as a .exe file in `./build/Ouptut/cloudfuse.exe`. Then this file can be uploaded to the release alongside the sha256 checksum manually.