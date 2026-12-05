# Connectec to Server by OpenSSH

- Open PowerShell as Administrator, and run the following command to install OpenSSH Client:

    ```powershell
        Add-WindowsFeature -Name OpenSSH-Client

        Get-Service -Name ssh*
    ```

- Connect to the server using SSH

    ```powershell
        ssh <username>@<server_ip>
    ```

# Add the HP Smart Tank 580 printer

- Settings > Bluetooth & devices > Printers & scanners > Add device > Add manually > "Select a shared printer by name": `http://10.10.30.10/ipp/print`
