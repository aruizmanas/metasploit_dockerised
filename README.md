## 1. Launch the Containers

To start the Metasploit environment, run the following command in your terminal. This will pull the
images (if they don't exist yet) and start the services in the background:

```
docker-compose up -d
```

Note: The msf container is configured with a 5-second sleep delay in its entrypoint to ensure the
database is fully initialized before the console attempts to connect.

## 2. Accessing the Framework

Once the containers are running, you can drop into the interactive Metasploit console using:

```
docker-compose exec msf ./msfconsole
```

If you need to access a standard bash shell inside the container (e.g., to manually run msfvenom or check files), use:

```
docker-compose exec msf /bin/bash
```

## 3. Verifying Database Connectivity

Metasploit is significantly faster and more powerful when backed by a database. After entering the console, verify the connection status:
Code snippet

    msf6 > db_status
    Success: [*] Connected to msf. Connection type: postgresql.
    Failure: [*] postgresql selected, no connection. (Wait a few seconds and restart the containers if this persists).

If no connection to the database is reported:

    msf6 > db_status
    [*] postgresql selected, no connection

Connect msfconsole to our running postgres instance:

    msf6 > db_connect msf:password@127.0.0.1:5432/msf
    [*] Connected to Postgres data service: 127.0.0.1/msf
    msf6 > db_status
    [*] Connected to msf. Connection type: postgresql. Connection name: local_db_service.


## 4. Network Configuration (Host Mode)

Because we are using network_mode: "host", the container shares your host machine’s networking stack.

    LHOST: When setting up a listener, set your LHOST to your host machine's actual IP address (e.g., 192.168.1.50).

    Scanning: When using db_nmap, the scans will originate directly from your host IP, allowing for more accurate OS fingerprinting and faster discovery.

    Port Conflicts: Ensure no other service is using port 5432 (Postgres) or your intended shell ports (e.g., 4444) on the host machine before starting.

## 5. Maintenance and Persistence

Your data is mapped to local directories to ensure you don't lose progress when the container stops.
Directory	Purpose
./msf_db	Contains the PostgreSQL database files (hosts, loot, notes).
./msf_data	Contains your .msf4 folder (history, custom modules, gems).

To Update Metasploit:
Since Rapid7 updates the framework daily, you should periodically refresh your image:

```
docker-compose pull
docker-compose up -d
```

To Stop the Lab:

```
docker-compose down
```
