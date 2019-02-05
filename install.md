# How to install the installer

###### _The project is currently in an early stage of development._

The easy installation of the installer:

1. **Install by download from version:**
    - Go to [releases](https://github.com/YetAnotherPackageInstaller/YAPI/releases) and dowload the version you want.
    - If is a zip you must unzip:
    ```
        unzip YAPI*.zip
    ```
    - If is a tar.gz:
    ```
        tar zxvf YAPI*.tar.gz
    ```
    - Now move into YAPI directory and execute the install script:
    ```
        cd YAPI
        ./install.sh
    ```

2. **Install by wget:**
    ```
        wget https://raw.githubusercontent.com/YetAnotherPackageInstaller/YAPI/install.sh -O - | sudo bash -
    ```
    This command clones the repository, delete all the useless files and start the installation of the installer. 

3. **Install by clone from master:**
    - Clone the repository by:
        ```
            git clone https://github.com/YetAnotherPackageInstaller/YAPI.git --depth 1
        ```
    - Then change directory into YAPI:
        ```
            cd YAPI
        ```
    - Run the installer of YAPI:
        ```
            ./install.sh
        ```
