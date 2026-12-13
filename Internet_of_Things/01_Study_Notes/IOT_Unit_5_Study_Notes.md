# Unit 5: Forming IoT Network

**Course:** 23CSE3013 - Internet of Things  
**Unit:** V - Forming IoT Network (9 hours) | **CO5 (Level 5): Build IoT and cloud applications using microcontrollers**  
**Prepared from:** `Unit_5_IoT.pptx` (84 slides) - Prof. Ujjwala N. Salunkhe. Syllabus: time synchronization on Raspberry Pi using timedatectl and NTP configuration; Docker basics and architecture, running a Docker image on RPi; GitHub basics and sample project; TDD introduction; database interfacing basics, installing LAMP server on RPi; ESP32/ESP8266 publishing data to Raspberry Pi LAMP server and Firebase.

---

## 0. How to use these notes

1. Sections 1-2 (NTP + timedatectl) are pure theory-plus-commands - learn the **stratum hierarchy** and the exact **command sequence**.
2. Sections 4-6 (Docker, GitHub, TDD) are definition-heavy; the **Red-Green-Refactor** cycle and the **containers vs VMs** contrast are the likely questions.
3. Sections 7-9 are the **hands-on core** (LAMP installation, ESP-to-LAMP project, Firebase) - CO5 is a "build" outcome, so expect program/procedure questions; practise the command chains by hand.
4. A few deck sections (Ubuntu/OS-for-IoT figures, GitHub screenshots, VM-comparison figures) are image-only; those subsections carry a brief flag plus standard exam-ready content.
5. Revise with Sections 11-12 and practise with Section 13.

---

## 1. Network Time Protocol (NTP)

### 1.1 What it is and why clocks drift

- **NTP** is the protocol widely used for **synchronizing the clocks of computers/devices over a network**; developed by **David Mills in 1981 at the University of Delaware**; it synchronizes hosts on a **TCP/IP** network.
- Every networked host has an inbuilt **system clock** used for timestamp logs, certificate validation, and scheduled tasks. On most devices it is a **software-based clock** relying on the CPU and internal timers.
- The system clock is **volatile** (resets) and suffers **"clock drift"** - the device gradually loses time over long periods. Hence the need for network synchronization.

### 1.2 Why synchronized clocks matter (5 reasons)

| Need | Explanation |
|---|---|
| **Logging and troubleshooting** | Devices generate syslogs (configuration changes, errors, incidents); accurate timestamps are essential to understand event order and to **correlate events across multiple devices** |
| **Security (authentication and encryption)** | **IPsec and SSL/TLS** rely on synchronized clocks; IPsec uses time-based elements in authentication (out-of-sync clocks make it fail); **certificates have validity periods** - a wrong clock breaks certificate validation and secure-connection setup |
| **Compliance** | Regulations such as **PCI DSS, HIPAA, GDPR** mandate accurate timekeeping for logging/auditing; synchronization provides a consistent, accurate audit trail |
| **Time-based access lists** | Time-based **ACLs / firewall rules** allow or deny traffic by time of day; an inaccurate clock means the policies are not enforced correctly |
| **Network automation** | Scheduled tasks (backups, configuration updates, scripts) depend on the clock; unsynchronized clocks make them run at wrong times or not at all |

### 1.3 Protocol operation

- NTP is a **stateless, request-response protocol** using **IP/UDP on destination port 123** to exchange **NTP timestamps**, calculating the current time **accurately to within microseconds**.
- Timestamps track the number of seconds passed since a reference point; **NTP messages exchange only timestamps**.
- Every device asks its **upstream NTP server** for the time. Somewhere in the chain, a device must learn time from a **highly accurate source - the reference clock**: an **atomic clock or GPS satellite**; in many networks it is a purpose-built device with a **GPS receiver** or an external Internet time server such as **time1.google.com**.
- **Atomic clock:** measures time via the **vibrations/oscillations of atoms**; among the most accurate timekeeping devices ever created. **Cesium atomic clocks** (laboratory grade) stay accurate to within **1 second in millions of years**. **GPS satellites carry cesium and rubidium atomic clocks** to synchronize their time signals.

### 1.4 Stratum levels

- The **stratum** defines how far (in **hops**) a client is from an **authoritative time source**.
- **Stratum 0** = the time source itself (atomic clock / GPS) at the top of the hierarchy.  
  **Stratum 1** = device getting time directly from the source.  
  **Stratum 2** = device getting time from a stratum-1 server, and so on.  
  **Maximum stratum level = 16.**

---

## 2. Time synchronization on the Raspberry Pi

### 2.1 The problem and the default tool

- The RPi has **no built-in real-time clock (RTC)** - it cannot keep time while powered off. Options: **USB RTC** add-ons (or boards like Rock SBC), or **network time sync via NTP**.
- Raspberry Pi OS uses the inbuilt **timedatectl package**: it **periodically calls time servers using NTP** and sets the returned time on the Pi.
- By default the Pi uses the **NTP pool** - a pool of servers that maintains accurate time and **automatically boots servers that drift**.

### 2.2 Changing the time-sync servers (timesyncd)

```bash
nano /etc/systemd/timesyncd.conf          # edit config
# find:  FallbackNTP=0.debian.pool.ntp.org 1.debian.pool.ntp.org 2.debian...
# replace with your servers, e.g.:  FallbackNTP=time.nist.gov
# save: CTRL+X, Y, ENTER
sudo systemctl restart systemd-timesyncd  # apply
timedatectl show-timesync                 # verify
```

**Full workflow (set a specific NTP server, e.g. 192.168.0.1):**

1. `timedatectl show-timesync --all` - detailed current synchronization status.
2. `sudo vi /etc/systemd/timesyncd.conf` - open with superuser permissions.
3. Add the line `NTP=192.168.0.1` - save and exit.
4. `sudo systemctl restart systemd-timesyncd` - restart to apply.
5. `timedatectl show-timesync --all` - confirm the NTP server is now 192.168.0.1.
6. `date` - display the current system time and check accuracy.

### 2.3 Enabling / disabling network time sync

```bash
sudo timedatectl set-ntp true     # enable
sudo timedatectl set-ntp false    # disable
timedatectl                       # confirm configuration
```

### 2.4 The classic ntp package (alternative)

```bash
sudo apt-get update
sudo apt-get install ntp
sudo nano /etc/ntp.conf      # config in /etc/
# uncomment a server line and set the IP, e.g.:  server 192.168.1.1
# save: CTRL+X, Y, ENTER
sudo service ntp start       # start the service
sudo service ntp status      # check status
```

---

## 3. OS for IoT applications, Ubuntu, and file systems

> Note: slides 15-21 in the deck are **image-based** (Ubuntu OS, OS-for-IoT characteristics, OS-selection parameters, file-system operations and structure). The syllabus coverage is: **installing Ubuntu OS on RPi, Ubuntu CLI commands, installing libraries, and understanding file systems**. Below is the exam-ready framing of that coverage.

- **Why an OS at all (from the Unit 4 base):** the OS is the bridge between user and hardware - it manages CPU, memory, disks, printers, establishes the user interface, and provides services to applications. Raspbian is the Pi's default; **Ubuntu** is a popular alternative that installs on the RPi for IoT gateway duties.
- **Characteristics expected of an IoT OS** (figure topic): lightweight footprint for constrained memory/storage, real-time or near-real-time responsiveness, connectivity/networking support, security/updates, and support for the device's peripherals.
- **Parameters for selecting an OS for a specific IoT application** (figure topic): hardware resources (RAM/flash/CPU), real-time needs, connectivity stack, community/library support, power profile, and security/update model.
- **Understanding file systems** (figure topic): the Linux directory structure and the day-to-day commands used on the Pi/Ubuntu:

| Command | Purpose |
|---|---|
| `pwd` / `ls` / `ls -al` | Print working directory / list files (with details) |
| `cd <dir>` | Change directory |
| `mkdir` / `rm` / `rmdir` | Create / remove files / remove empty directories |
| `cp` / `mv` | Copy / move-rename |
| `nano` / `vi` | Edit text files (used throughout this unit's configs) |
| `chmod` / `chown` | Change permissions / ownership (used on /var/www/html) |
| `apt update` / `apt install` | Refresh package lists / install packages |
| `systemctl restart <svc>` / `service <svc> status` | Manage services (timesyncd, apache2, ntp) |

---

## 4. Containerization and Docker

### 4.1 What containerization is (AWS source in slides)

- **Containerization** is a **software deployment process that bundles an application's code with all the files and libraries it needs to run on any infrastructure**.
- Traditionally you installed the version matching your machine's OS (Windows package on Windows machines); with containerization, **one package - a container - runs on all types of devices and operating systems**.

### 4.2 Advantages (4)

| Advantage | Meaning |
|---|---|
| **Portability** | Deploy applications in multiple environments **without rewriting code**; build once, run the same containers on Linux and Windows; upgrade legacy applications via container deployment |
| **Scalability** | Containers are **lightweight** and run efficiently; a VM can launch a containerized application **faster because it need not boot an OS**; easily run multiple containers per machine; the cluster shares one OS but **containers do not interfere with each other** |
| **Fault tolerance** | Multiple containers run **microservices** on the cloud; because containerized microservices operate in **isolated user spaces**, a single faulty container does not affect the others - increasing **resilience and availability** |
| **Agility** | Isolated computing environments let developers troubleshoot and change code **without interfering with the OS, hardware, or other services**; shorter release cycles, faster updates |

### 4.3 Use cases (2)

1. **Cloud migration (lift-and-shift):** encapsulate legacy applications in containers and deploy them in a cloud environment - modernize **without rewriting the entire software code**.
2. **IoT devices:** IoT devices have **limited computing resources**, making manual software updates complex; containerization lets developers **deploy and update applications across IoT devices easily**.

### 4.4 Working, images, and the layer stack

- Containerization builds **self-sufficient software packages** that perform consistently regardless of the machine.
- Developers create and deploy **container images** - files containing the information needed to run a containerized application - using tools that follow the **Open Container Initiative (OCI) image specification** (an open-source group providing a standardized image format).
- **Container images are read-only** - the computer system cannot alter them.
- The containerized system stack (bottom to top): **Infrastructure -> Operating system -> Container engine -> Application and dependencies** (the image sits at the top).

### 4.5 Container orchestration

- **Container orchestration** = software technology for the **automatic management of containers** - necessary because a modern cloud application may contain **thousands of microservices** in containers, impossible to manage manually.
- **Benefits:** orchestrators **automatically start, stop, and manage** containers; let developers **scale cloud applications precisely**; **avoid human errors**; verify containers are deployed with **adequate resources** from the host platform.

### 4.6 The three technologies

| Technology | Role |
|---|---|
| **Docker (Docker Engine)** | Popular **open-source container runtime** to build, deploy, and test containerized applications across platforms; Docker containers are self-contained packages of applications and related files created with the Docker framework |
| **Linux** | Open-source OS with **built-in container technology**; Linux containers are self-contained environments running multiple Linux applications on one host; they **do not copy the entire OS** - they consist of the necessary functionalities allocated in the **Linux namespace** |
| **Kubernetes** | Popular open-source **container orchestrator** to deploy, scale, and manage vast numbers of microservices; uses a **declarative model** that makes automating containers easier |

### 4.7 Docker the platform

- Docker packages applications **and their dependencies** into units called **containers**; each container is a **virtualized, isolated instance** including everything needed to run independently.
- Containers are **lightweight and portable** and run consistently in any environment supporting Docker: **on-premises systems, cloud servers, or container clusters**.

### 4.8 Installing Docker on the RPi (5 steps) and testing

```bash
# 1. Update and upgrade
sudo apt update && sudo apt upgrade
# 2. Install via the official script (pipes the script into the shell)
curl -sSL https://get.docker.com | sh
# 3. Add your user to the docker group so it can interact with Docker
sudo usermod -aG docker $USER
# 4. Log out and back in for the group change to take effect
logout
# 5. Verify the docker group membership
groups
```

**Testing:** `docker run hello-world` - Docker downloads, sets up, and runs the **hello-world** container; the success message confirms the installation works.

### 4.9 Containers vs virtual machines

> The deck presents this as figures (slides 33-34); the standard contrast below is the exam-ready version.

| Aspect | Container | Virtual machine |
|---|---|---|
| Virtualizes | The **application + dependencies**, sharing the **host OS kernel** | The **whole machine** - each VM runs its own **guest OS** on a hypervisor |
| Size / boot | Lightweight; starts in **seconds** (no OS boot) | Heavy (GBs); boots a full OS |
| Isolation | Process-level isolation (user spaces) | Stronger, hardware-level isolation |
| Density | Many containers per host | Fewer VMs per host |
| Portability | Same image runs anywhere Docker runs | Less portable across hypervisors/clouds |

---

## 5. GitHub basics

> Slides 38-41 are screenshots (overview, account creation, Windows installation, sample project); the workflow below is the exam-ready version.

- **GitHub overview:** a cloud platform for **hosting Git repositories** - version control, collaboration, pull requests, issues; the standard home for open-source IoT project code.
- **Creating an account:** sign up with an email at github.com, choose a username, verify the address.
- **Installing Git:** on Windows use the Git for Windows installer (Git Bash + GUI); on the Raspberry Pi: `sudo apt install git`.
- **Download and run a sample project (GitHub project flow):**

```bash
git clone https://github.com/<user>/<project>.git   # download the repo
cd <project>                                        # enter it
# read the README, install requirements, then run the sample
python3 <sample>.py
```

---

## 6. Test-Driven Development (TDD)

### 6.1 Definition and cycle

- **TDD** is a software development methodology focused on an **iterative development cycle in which test cases are written before the actual feature or function**.
- It repeats **short development cycles**, combining **building and testing**; it ensures code correctness and **indirectly evolves the design and architecture** of the project.
- Simple flavour: before writing an add-numbers function, write the test first - `assert 1 + 1 == 2`.

**The Red-Green-Refactor cycle:**

1. **Add a test** to the test suite.
2. **(Red)** Run all tests to ensure the new test **fails**.
3. **(Green)** Write **just enough code** to make that single test pass; run all tests.
4. **(Refactor)** Improve the initial code **while keeping the tests green**.
5. **Repeat.**

### 6.2 Worked Python example (from the slides)

```python
# Step 1 - RED: call an undefined function
assert add(1, 1) == 2
# NameError: 'add' is not defined -> the "red" step

# Step 2 - define a stub (returns nothing)
def add(num1, num2):
    return
assert add(1, 1) == 2
# NameError gone, but now AssertionError - the empty function
# returns None, so 1 + 1 != 2 with this implementation

# Step 3 - GREEN: implement just enough logic
def add(num1, num2):
    return num1 + num2
assert add(1, 1) == 2
# passes - the cell shows the green dot
```

**The two error types to name in an answer:** **NameError** (calling something not yet defined - the red step) vs **AssertionError** (the test ran but the expectation failed - empty/stub implementation).

---

## 7. Database interfacing and the LAMP server on the RPi

### 7.1 Options for databases on the RPi

- Install the database server **directly** (SQL variants, Apache) **or via Docker**.
- Or create the database **on the cloud**: **Firebase, AWS DynamoDB**, etc.

### 7.2 LAMP overview

- **LAMP = Linux, Apache, MySQL, PHP** - a software bundle used for **web development**. On the Pi, Raspbian is the L; **phpMyAdmin** is added to manage the database through a **web interface**.

### 7.3 Step 1 - Apache2 (the web server)

- **Apache2** is the most widely used web server software: it **handles requests to access web pages** and generates the document to serve (.html, .php, etc.).

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install apache2 -y
cd /var/www/html          # web root
ls -al                    # should list index.html
hostname -I               # get the RPi IP address
# open http://<RPi-IP> (e.g. http://192.168.1.86) in any LAN browser
```

### 7.4 Step 2 - PHP

- **PHP (Hypertext Preprocessor)** is a **server-side scripting language** for **dynamic web applications**; a PHP file contains `<?php ... ?>` tags and ends with **.php**.

```bash
sudo apt install php -y
sudo rm index.html                       # clear the default page
sudo nano index.php                      # create a test script
# inside index.php:  <?php echo "hello world"; ?>
sudo service apache2 restart             # apply
# verify "hello world" at http://<RPi-IP>, then:
sudo rm index.php
```

### 7.5 Step 3 - MySQL (MariaDB Server)

```bash
sudo apt install mariadb-server php-mysql -y
sudo service apache2 restart
sudo mysql_secure_installation    # slides: "sudo mysql secure installation"
```

**The secure-installation prompts (in order):**

1. *Enter current password for root* - press Enter.
2. **Y** - set root password; type the new password (remember it - needed later).
3. **Y** - remove anonymous users.
4. **Y** - disallow root login remotely.
5. **Y** - remove test database and access to it.
6. **Y** - reload privilege tables now.  
   Finish message: **"Thanks for using MariaDB!"**

**If phpMyAdmin login fails, create a new user:**

```sql
sudo mysql --user=root --password
create user admin@localhost identified by 'your password';
grant all privileges on *.* to admin@localhost;
FLUSH PRIVILEGES;
exit;
```

### 7.6 Step 4 - phpMyAdmin

- **phpMyAdmin** is a **free software tool written in PHP** to **administer MySQL over a web interface**.

```bash
sudo apt install phpmyadmin -y
# prompts: select apache2 | Configure with dbconfig-common? Yes | type password
sudo phpenmod mysqli              # enable the PHP MySQLi extension
sudo service apache2 restart
```

- If `http://<RPi-IP>/phpmyadmin` shows **"Not Found"**, link the folder into the web root:

```bash
sudo ln -s /usr/share/phpmyadmin /var/www/html/phpmyadmin
ls                                 # now lists phpmyadmin
# reload http://<RPi-IP>/phpmyadmin -> login page
# Username = root (or the admin user created above) + your password
```

### 7.7 Step 5 - permissions for the web folder

```bash
ls -lh /var/www/
sudo chown -R pi:www-data /var/www/html/
sudo chmod -R 770 /var/www/html/
ls -lh /var/www/                  # verify ownership/permissions
```

Result: the Pi is a working **LAMP server (Apache2 + MySQL + PHP) with phpMyAdmin** for easier database management.

---

## 8. Case study: ESP32/ESP8266 publish data to the RPi LAMP server

### 8.1 Prepare the MySQL database (phpMyAdmin)

1. Login at `http://<RPi-IP>/phpmyadmin`.
2. **Create the database:** Databases menu -> name **esp_data** -> collation **utf8mb4_general_ci** -> Create.
3. **Create the SQL table:** select esp_data in the left sidebar -> create a table named **SensorData** (the PHP script below expects sensor, location, value1, value2, value3, and a timestamp).

### 8.2 Two PHP scripts in /var/www/html

**a) Receiver - post-esp-data.php** (receives incoming requests from the ESP32/ESP8266 and inserts the data into MySQL):

```bash
nano /var/www/html/post-esp-data.php
```

Edit the three variables with your details:

```php
$dbname   = "esp_data";              // your database name
$username = "root";                  // your database user
$password = "YOUR USER PASSWORD";    // your database user password
```

Visiting `http://<RPi-IP>/post-esp-data.php` confirms the script is in place.

**b) Display - esp-data.php** (shows all database content as a web page):

```bash
nano /var/www/html/esp-data.php
# same $dbname / $username / $password edits
```

Open `http://<RPi-IP>/esp-data.php` and **refresh to see the latest readings**.

### 8.3 Prepare the ESP32/ESP8266

- The **BME280** sensor module communicates via the **I2C protocol** - wire it to the board's I2C pins (SDA/SCL).
- Program via **Arduino IDE** with the **ESP32/ESP8266 board add-on installed**, plus the **BME280 library and Adafruit Sensor library**.

**Code essentials:**

```c
const char* ssid       = "REPLACE WITH YOUR SSID";
const char* password   = "REPLACE WITH YOUR PASSWORD";
const char* serverName = "http://Your-Raspberry-Pi-IP-Address/post-esp-data.php";
// e.g. "http://192.168.1.86/post-esp-data.php"
```

In `loop()`, an **HTTP POST is made every 30 seconds** with the latest BME280 readings:

```c
http.begin(serverName);                                          // URL path
http.addHeader("Content-Type", "application/x-www-form-urlencoded");
String httpRequestData = "api_key=" + apiKeyValue
                       + "&sensor="   + sensorName
                       + "&location=" + sensorLocation
                       + "&value1="   + String(bme.readTemperature())
                       + "&value2="   + String(bme.readHumidity())
                       + "&value3="   + String(bme.readPressure()/100.0F);
int httpResponseCode = http.POST(httpRequestData);
```

(For testing you can swap in a hardcoded string: `"api_key=tPmAT5Ab3j7F9&sensor=BME280&location=Office&value1=24.75&value2=49.54&value3=1005.14"`.)

### 8.4 Demonstration flow

1. Let the ESP collect readings and **publish to the server**; the **Arduino Serial Monitor** shows the POST results.
2. `http://<RPi-IP>/esp-data.php` lists **all readings stored in the database** (refresh for the latest).
3. **phpMyAdmin** manages the **SensorData** table - browse, edit, delete rows.

**End-to-end chain (CO5):** BME280 (I2C) -> ESP32/ESP8266 (HTTP POST every 30 s) -> Apache2/PHP on the Pi -> MySQL (esp_data.SensorData) -> phpMyAdmin/web page.

---

## 9. Case study: Raspberry Pi to Firebase (pyrebase)

- The deck's closing example pushes sensor data from the Pi to **Google Firebase** using the **pyrebase** library and an **MLX90614** infrared temperature sensor over **I2C** (the syllabus also lists AWS and Azure as cloud options - AWS DynamoDB was named in the database-interfacing slide; the deck demonstrates Firebase with code).

```python
import time, board
import busio as io
import adafruit_mlx90614
import pyrebase

i2c = io.I2C(board.SCL, board.SDA, frequency=100000)
mlx = adafruit_mlx90614.MLX90614(i2c)

config = {
    "apiKey":        "database-secret",
    "authDomain":    "project-id.firebaseapp.com",
    "databaseURL":   "https://database-url.firebaseio.com",
    "storageBucket": "project-id.appspot.com",
}
firebase = pyrebase.initialize_app(config)
db = firebase.database()

print("Send Data to Firebase Using Raspberry Pi")
while True:
    ambient_string = "{:.2f}".format(mlx.ambient_temperature)
    # ... push ambient_string to the Firebase database each cycle
```

**The four config keys to memorize:** `apiKey`, `authDomain`, `databaseURL`, `storageBucket`. The pattern: initialize the app with the config, obtain a **database()** handle, then write sensor readings from within the loop.

---

## 10. Common exam mistakes

1. Saying NTP is connection-oriented or runs on TCP port 123 - it is a **stateless request-response protocol over UDP port 123**.
2. Getting stratum directions backwards: the **source is stratum 0**; a device reading directly from it is **stratum 1**; **16 is the maximum**.
3. Attributing NTP to the wrong person/year - **David Mills, 1981, University of Delaware**.
4. Forgetting the RPi's key limitation: **no built-in RTC**, hence network time sync (or a USB RTC add-on).
5. Mixing the two config files: **/etc/systemd/timesyncd.conf** (timedatectl/systemd-timesyncd) vs **/etc/ntp.conf** (the ntp package).
6. Writing only "set time" for timedatectl - quote **set-ntp true/false**, **show-timesync**, and **systemctl restart systemd-timesyncd**.
7. Claiming container images are editable - they are **read-only**, built to the **OCI** specification.
8. Reversing the stack order: infrastructure -> OS -> **container engine** -> application and dependencies.
9. Calling Kubernetes a container runtime - it is an **orchestrator** (Docker is the runtime); Kubernetes uses a **declarative model**.
10. Saying Linux containers copy the whole OS - they reuse functionalities in the **Linux namespace**.
11. Forgetting `sudo usermod -aG docker $USER` + re-login - Docker commands fail without group membership.
12. TDD order errors: tests come **first**; the cycle is **Red (failing test) - Green (just enough code) - Refactor (clean up, stay green)**.
13. Confusing **NameError** (undefined function) with **AssertionError** (stub returns None) in the add() example.
14. Expanding LAMP wrongly - **Linux, Apache, MySQL, PHP** (PHP = Hypertext Preprocessor, a **server-side** scripting language).
15. Forgetting `sudo mysql_secure_installation` steps (root password, remove anonymous users, disallow remote root, drop test DB, reload privileges).
16. Missing the phpMyAdmin "Not Found" fix: **`sudo ln -s /usr/share/phpmyadmin /var/www/html/phpmyadmin`** and **`sudo phpenmod mysqli`**.
17. Wrong sensor/interface pairing in the ESP case study: the **BME280 uses I2C**; POSTs happen **every 30 seconds** with content type **application/x-www-form-urlencoded**.
18. Database/table names: **esp_data** database (collation **utf8mb4_general_ci**), **SensorData** table; scripts **post-esp-data.php** (insert) and **esp-data.php** (display).
19. Firebase config keys: **apiKey, authDomain, databaseURL, storageBucket** - via **pyrebase.initialize_app()** then **firebase.database()**.

---

## 11. Rapid revision

### 11.1 One-line definitions

| Term | Definition |
|---|---|
| NTP | David Mills (1981, Univ. of Delaware); stateless request-response clock sync over UDP port 123, microsecond accuracy |
| Clock drift | Gradual time loss of software clocks over long periods |
| Reference clock | Authoritative source (atomic clock / GPS); stratum 0 |
| Cesium / rubidium clocks | Atomic clocks in GPS satellites; cesium accurate to 1 s in millions of years |
| Stratum | Hop distance from the time source; 0 = source, max 16 |
| timedatectl | RPi OS default time-sync package; uses the NTP pool |
| timesyncd.conf | /etc/systemd/timesyncd.conf - edit FallbackNTP/NTP lines, restart systemd-timesyncd |
| ntp.conf | /etc/ntp.conf - server lines for the classic ntp package |
| IoT OS traits | Lightweight, responsive, connected, secure, peripheral support |
| Containerization | Bundling app code + files + libraries to run on any infrastructure |
| Container image | Read-only file with everything needed to run the app; OCI-standard |
| Container stack | Infrastructure -> OS -> Container engine -> Application + dependencies |
| Orchestration | Automatic start/stop/scale/manage of many containers (Kubernetes, declarative) |
| Docker | Open-source container runtime (Docker Engine) building self-contained packages |
| Linux containers | Use Linux namespaces - no full OS copy |
| hello-world | Docker's standard installation test container |
| GitHub | Git repository hosting for version control and collaboration |
| TDD | Write tests before code; Red-Green-Refactor loop |
| NameError / AssertionError | Undefined function vs failed expectation (stub) |
| LAMP | Linux + Apache2 (web server) + MySQL/MariaDB (DB) + PHP (server-side scripts) |
| phpMyAdmin | Free PHP tool administering MySQL via a web interface |
| MariaDB secure installation | Sets root password, removes anonymous users/remote root/test DB |
| esp_data / SensorData | Database name (utf8mb4_general_ci) / readings table |
| post-esp-data.php | PHP receiver: inserts ESP HTTP-POST data into MySQL |
| esp-data.php | PHP display: renders all stored readings |
| BME280 | I2C temperature/humidity/pressure sensor on the ESP |
| x-www-form-urlencoded | Content-type header of the ESP's HTTP POST |
| pyrebase | Python wrapper for Firebase (initialize_app + database()) |
| MLX90614 | IR temperature sensor read over I2C in the Firebase case study |

### 11.2 Mnemonics

- NTP needs: **"Logs Secure Compliance ACLs Automation"** (5 reasons to sync clocks).
- NTP numbers: **"Port 123, Stratum 16 max, 1-second-in-millions-of-years cesium."**
- Container wins: **"Please Scale Faults Agilely"** = Portability, Scalability, Fault tolerance, Agility.
- Docker-on-Pi order: **"Update, Curl, Group, Logout, Groups."**
- TDD: **"Red before Green, Refactor in between."**
- LAMP: **"Linux Apache MySQL PHP"** (+ phpMyAdmin as the friendly face).
- ESP data POST: **"api_key, sensor, location, value1-3, every 30 seconds."**
- Firebase config: **"A-D-D-S"** = apiKey, authDomain, databaseURL, storageBucket.

### 11.3 Quick reference

```text
NTP      : UDP 123 | stateless req-resp | timestamps only | microsecond accuracy
           | stratum 0 source / 1 direct / 2 from 1 / max 16 | Mills 1981
timectl  : no RTC on RPi | NTP pool default | nano /etc/systemd/timesyncd.conf
           | FallbackNTP=time.nist.gov | systemctl restart systemd-timesyncd
           | timedatectl set-ntp true|false | show-timesync --all | date
ntp pkg  : apt install ntp | /etc/ntp.conf | server 192.168.1.1
           | service ntp start | service ntp status
Docker   : bundle code+deps | images read-only (OCI) | stack: Infra>OS>Engine>App
           | portability/scalability/fault-tolerance/agility
           | lift-and-shift + IoT updates | Kubernetes orchestrates (declarative)
           | apt update&&upgrade | curl -sSL get.docker.com | sh
           | usermod -aG docker $USER | logout | groups | docker run hello-world
TDD      : test first | add test > RED run-fail > GREEN minimal code > REFACTOR > repeat
           | NameError = undefined | AssertionError = stub failed
LAMP     : apt install apache2 -y | /var/www/html | hostname -I
           | apt install php -y | index.php echo "hello world" | apache2 restart
           | apt install mariadb-server php-mysql -y | mysql_secure_installation
           | apt install phpmyadmin -y | phpenmod mysqli
           | ln -s /usr/share/phpmyadmin /var/www/html/phpmyadmin
           | chown -R pi:www-data /var/www/html | chmod -R 770 /var/www/html
ESP->LAMP: esp_data (utf8mb4_general_ci) | SensorData table
           | post-esp-data.php ($dbname/$username/$password) | esp-data.php display
           | BME280 I2C | Arduino IDE + BME280 + Adafruit libs | POST every 30 s
           | Content-Type: application/x-www-form-urlencoded
Firebase : pyrebase | config: apiKey, authDomain, databaseURL, storageBucket
           | initialize_app(config).database() | MLX90614 via I2C
```

---

## 12. Exam scenario frameworks (CO5 = "build applications")

### 12.1 "Configure time sync" answer

```text
1. Problem: RPi has no built-in RTC -> clock resets and drifts.
2. Default: timedatectl package + NTP pool.
3. Custom server: edit /etc/systemd/timesyncd.conf (NTP= or FallbackNTP=),
   restart systemd-timesyncd, verify show-timesync, check with date.
4. Alternative: install ntp, edit /etc/ntp.conf (server <IP>), service start.
```

### 12.2 "Explain the IoT data pipeline" answer

```text
1. Sensor (BME280, I2C) on ESP32/ESP8266 end node.
2. Firmware: Wi-Fi credentials + serverName; loop() HTTP POST every 30 s
   (form-urlencoded; api_key, sensor, location, value1-3).
3. Gateway: RPi LAMP - Apache2 receives, post-esp-data.php inserts into
   MySQL esp_data.SensorData.
4. View/manage: esp-data.php page + phpMyAdmin.
5. Cloud variant: pyrebase config -> Firebase Realtime Database.
```

### 12.3 "Set up the server" answer

```text
1. Update/upgrade; install apache2; test index.html via hostname -I.
2. Install php; index.php echo test; restart apache2.
3. Install mariadb-server php-mysql; mysql_secure_installation prompts.
4. Install phpmyadmin (apache2 + dbconfig-common); phpenmod mysqli;
   symlink into /var/www/html if Not Found.
5. Fix ownership/permissions: chown -R pi:www-data, chmod -R 770.
```

---

## 13. Practice questions

### 13.1 MCQs

1. NTP was developed by:
   - A) Tim Berners-Lee
   - B) David Mills in 1981
   - C) Vint Cerf in 1974
   - D) Kevin Ashton in 1999

2. NTP exchanges its messages over:
   - A) TCP port 123
   - B) UDP port 123
   - C) UDP port 5353
   - D) TCP port 80

3. The NTP time source itself (atomic clock/GPS) is assigned stratum:
   - A) 0
   - B) 1
   - C) 15
   - D) 16

4. GPS satellites keep time using:
   - A) quartz clocks only
   - B) cesium and rubidium atomic clocks
   - C) solar clocks
   - D) network time

5. The Raspberry Pi lacks which component, motivating NTP sync?
   - A) Ethernet port
   - B) GPU
   - C) Built-in RTC
   - D) USB controller

6. The timesyncd configuration file lives at:
   - A) /etc/ntp/timesyncd
   - B) /etc/systemd/timesyncd.conf
   - C) /etc/init.d/timesync
   - D) /var/log/timesyncd.conf

7. Which command disables network time sync?
   - A) sudo timedatectl set-ntp false
   - B) sudo systemctl stop date
   - C) timedatectl disable
   - D) sudo ntp off

8. Container images are:
   - A) editable at runtime
   - B) read-only, built to the OCI specification
   - C) copies of the host OS
   - D) virtual hard disks

9. The correct container-stack order (bottom to top) is:
   - A) OS -> Infrastructure -> Application -> Engine
   - B) Infrastructure -> OS -> Container engine -> Application and dependencies
   - C) Engine -> OS -> Infrastructure -> Application
   - D) Application -> Engine -> OS -> Infrastructure

10. Kubernetes is best described as:
    - A) a container runtime
    - B) a declarative container orchestrator
    - C) a web server
    - D) a database

11. After installing Docker on a Pi, you verify group membership with:
    - A) whoami
    - B) groups
    - C) docker ps
    - D) sudo docker --check

12. In TDD, the correct cycle is:
    - A) Green-Red-Refactor
    - B) Red-Green-Refactor
    - C) Refactor-Red-Green
    - D) Code-Test-Deploy

13. Calling an undefined function in a Python TDD test raises:
    - A) AssertionError
    - B) NameError
    - C) TypeError
    - D) KeyError

14. In LAMP, the letters stand for:
    - A) Linux, Apache, MySQL, PHP
    - B) Linux, Apache, MongoDB, Python
    - C) Lambda, API, MySQL, Perl
    - D) Localhost, Apache, MariaDB, Postgres

15. In the ESP-to-LAMP case study, the BME280 sensor connects via:
    - A) SPI
    - B) UART
    - C) I2C
    - D) 1-Wire

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | David Mills, 1981, University of Delaware |
| 2 | B | Stateless request-response over IP/UDP port 123 |
| 3 | A | Source at top = stratum 0 |
| 4 | B | Each GPS satellite carries cesium + rubidium clocks |
| 5 | C | No built-in RTC; time syncs from network |
| 6 | B | /etc/systemd/timesyncd.conf |
| 7 | A | sudo timedatectl set-ntp false |
| 8 | B | OCI-standard, read-only images |
| 9 | B | Infrastructure -> OS -> engine -> application + dependencies |
| 10 | B | Orchestrator with a declarative model |
| 11 | B | groups lists the docker group |
| 12 | B | Add test -> red -> green -> refactor |
| 13 | B | NameError = not defined (red step) |
| 14 | A | Linux, Apache, MySQL, PHP |
| 15 | C | BME280 talks I2C (SDA/SCL) |

---

### 13.2 Short-answer questions

**Q1. Define NTP and give three reasons synchronized clocks are needed.**

**Answer:** NTP (David Mills, 1981) synchronizes device clocks over a network using stateless request-response exchanges of timestamps on UDP port 123. Any three: logging/troubleshooting (correlate syslogs across devices), security (IPsec/SSL-TLS time-based authentication; certificate validity), compliance (PCI DSS/HIPAA/GDPR audit trails), time-based ACLs, scheduled automation tasks.

---

**Q2. Explain the stratum concept.**

**Answer:** Stratum measures hops from the authoritative time source: the source (atomic clock/GPS satellite) is stratum 0; a device reading directly from it is stratum 1; a device reading from a stratum-1 server is stratum 2, and so on; 16 is the maximum level.

---

**Q3. List four timedatectl/systemd commands for time sync on the RPi.**

**Answer:** `sudo timedatectl set-ntp true|false` (enable/disable); `timedatectl show-timesync --all` (detailed status); `sudo systemctl restart systemd-timesyncd` (apply config changes); `date` (verify system time). Config edits go in /etc/systemd/timesyncd.conf.

---

**Q4. State the four advantages of containerization.**

**Answer:** Portability (build once, run on any OS without rewriting); scalability (lightweight, fast launch without OS boot, many per machine without interference); fault tolerance (isolated microservices - one faulty container does not affect others); agility (isolated environments, shorter release cycles).

---

**Q5. List the five steps to install Docker on a Raspberry Pi.**

**Answer:** 1) `sudo apt update && sudo apt upgrade`; 2) `curl -sSL https://get.docker.com | sh`; 3) `sudo usermod -aG docker $USER`; 4) log out and back in; 5) verify with `groups`, then test with `docker run hello-world`.

---

**Q6. Describe the Red-Green-Refactor cycle.**

**Answer:** Add a test to the suite; (Red) run all tests and confirm the new one fails; (Green) write just enough code for that test to pass and rerun; (Refactor) improve the code while keeping tests green; repeat. Ensures correctness and gradually evolves design.

---

**Q7. What is LAMP and what does each letter provide?**

**Answer:** Linux (Raspbian OS on the Pi), Apache2 (web server handling page requests, serving .html/.php from /var/www/html), MySQL/MariaDB (database server, secured via mysql_secure_installation), PHP (server-side scripting for dynamic pages); phpMyAdmin is added for browser-based database administration.

---

**Q8. Sketch the ESP32-to-LAMP data flow.**

**Answer:** BME280 (I2C) -> ESP32/ESP8266 posts every 30 s (form-urlencoded: api_key, sensor, location, value1-3) to `http://<RPi-IP>/post-esp-data.php` -> PHP inserts into MySQL database esp_data, table SensorData -> esp-data.php displays all readings; phpMyAdmin manages the table; refresh to see the latest.

---

### 13.3 Long-answer questions

**Q1. Explain NTP in detail: motivation, operation, reference clocks, and stratum levels.**

**Answer:** Software clocks are volatile and drift; five needs (logging, security, compliance, time-based ACLs, automation); NTP (Mills, 1981) is stateless request-response over UDP 123 exchanging timestamps with microsecond accuracy; devices query upstream servers until the chain reaches a reference clock (atomic clock/GPS; purpose-built GPS receivers or time1.google.com); cesium clocks accurate to 1 second in millions of years, GPS satellites carry cesium + rubidium clocks; stratum 0/1/2 up to 16 (Section 1).

---

**Q2. Describe time synchronization on the Raspberry Pi: the RTC problem, timedatectl, and the ntp package.**

**Answer:** No built-in RTC; options (USB RTC, network sync); timedatectl package queries the NTP pool periodically; changing servers via /etc/systemd/timesyncd.conf (FallbackNTP=time.nist.gov or NTP=192.168.0.1) + systemctl restart + show-timesync verification + date; set-ntp true/false; alternative ntp package: apt install ntp, /etc/ntp.conf server line, service ntp start/status (Section 2).

---

**Q3. Explain containerization: definition, advantages, use cases, working/OCI/layers, and orchestration.**

**Answer:** Definition (bundle code + files + libraries for any infrastructure); four advantages with examples; use cases (cloud migration/lift-and-shift; IoT device updates); working (self-sufficient packages, container images, OCI standard, read-only images; stack: infrastructure -> OS -> engine -> application + dependencies); orchestration (automatic management of thousands of microservices, precise scaling, error avoidance, resource verification); technologies: Docker Engine, Linux containers (namespace), Kubernetes (Section 4).

---

**Q4. Describe installing and testing Docker on the RPi, and contrast containers with virtual machines.**

**Answer:** Five install steps + hello-world test (Section 4.8); then the containers-vs-VMs table: what is virtualized (app vs whole machine), kernel sharing vs guest OS, size/boot speed, isolation strength, density, portability (Section 4.9).

---

**Q5. Explain TDD with the Python add() example.**

**Answer:** Definition (tests before code, short iterative cycles, evolves design); `assert add(1, 1) == 2` -> NameError (red); stub returning nothing -> AssertionError (empty implementation fails the expectation); implement `return num1 + num2` -> green; map every step onto Red-Green-Refactor and name both error types (Section 6).

---

**Q6. Walk through the complete LAMP installation on a Raspberry Pi.**

**Answer:** Apache2 (apt install, /var/www/html, index.html, hostname -I, browser test); PHP (apt install php, index.php echo "hello world", apache2 restart, remove test file); MariaDB (apt install mariadb-server php-mysql, mysql_secure_installation - all six prompts and "Thanks for using MariaDB!"); phpMyAdmin (install, apache2 + dbconfig-common prompts, phpenmod mysqli, ln -s fix for "Not Found", root/admin login); permissions (chown -R pi:www-data, chmod -R 770) (Section 7).

---

**Q7. Explain the ESP32/ESP8266-to-LAMP project end to end: database, PHP scripts, ESP preparation, and demonstration.**

**Answer:** phpMyAdmin: create esp_data (utf8mb4_general_ci) + SensorData table; post-esp-data.php receiver (edit $dbname/$username/$password) and esp-data.php display; ESP side: BME280 on I2C, Arduino IDE add-ons + BME280/Adafruit libraries, ssid/password/serverName constants, loop() HTTP POST every 30 s with form-urlencoded header and api_key/sensor/location/value1-3 payload; demonstration: serial monitor, esp-data.php page refresh, phpMyAdmin management (Section 8).

---

**Q8. Describe the Firebase case study and the database options for an RPi IoT network.**

**Answer:** Database options: direct server install (SQL variants, Apache) or Docker, or cloud databases (Firebase, AWS DynamoDB); Firebase via pyrebase: the four config keys (apiKey, authDomain, databaseURL, storageBucket), initialize_app + database() handle, MLX90614 IR sensor over I2C (busio, adafruit_mlx90614), loop formatting ambient temperature and pushing to the database (Section 9).

---

## 14. Glossary

| Term | Meaning |
|---|---|
| NTP | Network Time Protocol - UDP 123 clock synchronization |
| Clock drift | Gradual loss of time in software clocks |
| Syslog | Device event log needing accurate timestamps |
| PCI DSS / HIPAA / GDPR | Compliance regimes mandating accurate timekeeping |
| Time-based ACL | Firewall rule keyed to the time of day |
| Stratum | Hop level from the authoritative time source (0-16) |
| Cesium / rubidium clock | Atomic clocks (in GPS satellites and laboratories) |
| timedatectl / systemd-timesyncd | RPi's default time-sync package and service |
| NTP pool | Shared cluster of public time servers (default on the Pi) |
| ntp.conf | Config for the classic ntp daemon (/etc/ntp.conf) |
| Ubuntu | Alternative Linux OS installable on the RPi |
| Containerization | Bundling app code + files + libraries into portable containers |
| Container image | Read-only OCI-standard runnable image |
| OCI | Open Container Initiative - standard image format group |
| Container engine | Layer running containers (Docker Engine) |
| Orchestration | Automated container management (Kubernetes) |
| Kubernetes | Declarative open-source container orchestrator |
| Linux namespace | Mechanism giving Linux containers their isolated functionalities |
| hello-world | Canonical Docker test container |
| Git / GitHub | Version control / repository hosting platform |
| git clone | Download a repository to work on locally |
| TDD | Test-Driven Development - tests before code |
| Red-Green-Refactor | TDD cycle: fail, pass minimally, clean up |
| NameError / AssertionError | Undefined call vs failed expectation |
| LAMP | Linux, Apache, MySQL/MariaDB, PHP bundle |
| Apache2 | Web server serving /var/www/html |
| PHP / index.php | Server-side scripting language / default test script |
| MariaDB | MySQL-compatible database server on Raspbian |
| mysql_secure_installation | Security hardening wizard for MariaDB |
| phpMyAdmin | Web UI for MySQL administration |
| phpenmod mysqli | Enables the PHP MySQLi extension |
| ln -s | Symlink (brings phpmyadmin into the web root) |
| chown / chmod | Change ownership / permissions (pi:www-data, 770) |
| esp_data / SensorData | Case-study database and readings table |
| post-esp-data.php / esp-data.php | Insert / display PHP scripts |
| BME280 | I2C temperature-humidity-pressure sensor on the ESP |
| HTTP POST (30 s) | How the ESP publishes readings to the LAMP server |
| application/x-www-form-urlencoded | Content type of the ESP's POST body |
| Firebase | Google cloud database platform (Realtime Database) |
| pyrebase | Python Firebase wrapper (initialize_app, database) |
| MLX90614 | IR temperature sensor used in the Firebase example |
| AWS DynamoDB | AWS cloud database option for IoT data |

---

## 15. Unit 5 checklist

- [ ] State NTP's origin (Mills, 1981, Delaware) and its mechanics (UDP 123, stateless, timestamps, microseconds).
- [ ] List the five reasons for synchronized clocks with one line each.
- [ ] Explain the stratum hierarchy (0 = source, max 16) and GPS/atomic reference clocks.
- [ ] Explain the RPi's missing RTC and walk the timedatectl workflow (config edit, restart, verify, set-ntp).
- [ ] Do the same with the ntp package (/etc/ntp.conf, service start/status).
- [ ] Define containerization; give its four advantages and two use cases.
- [ ] Explain images (OCI, read-only) and the four-layer stack.
- [ ] Explain orchestration and the Docker/Linux/Kubernetes trio.
- [ ] Install Docker on a Pi (5 commands) and test with hello-world.
- [ ] Contrast containers with virtual machines.
- [ ] Summarize GitHub's role and the clone-run sample-project workflow.
- [ ] Define TDD and walk the Red-Green-Refactor cycle with the add() example (NameError vs AssertionError).
- [ ] Install LAMP end to end: Apache2, PHP, MariaDB (+ secure installation), phpMyAdmin (+ mysqli + symlink), permissions.
- [ ] Build the esp_data/SensorData database and both PHP scripts.
- [ ] Configure the ESP (BME280 I2C, credentials, POST every 30 s) and demonstrate the pipeline.
- [ ] Push Pi sensor data to Firebase with pyrebase (4 config keys) using the MLX90614.

---

**Course complete:** all five units of 23CSE3013 - Internet of Things now have notes + PDFs in `College_Studies/Internet_of_Things/01_Study_Notes/`.
