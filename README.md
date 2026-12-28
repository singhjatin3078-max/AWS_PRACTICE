# AWS Full Stack Application Deployment

## Task

We have created a full-stack application in which users can enter their names through the frontend, and all the added names are displayed on the same frontend page.

- **Frontend:** Allows users to enter and view names.
- **Backend:** Developed using Python Flask. A Python List is used to store the names received from the frontend.
- **Deployment:** Deploy the complete application on a single AWS EC2 instance.
- **Docker:** Separate Dockerfiles are created for the frontend and backend, along with a `docker-compose.yaml` file.

## Application Ports

| Component | Port |
|---|---:|
| Backend (Flask) | 5000 |
| Frontend (Express) | 3000 |

**Backend API Endpoint:** `http://<EC2_PUBLIC_IP>:5000/names`

## Deployment Steps

### Step 1: Create an AWS EC2 Instance

1. Log in to the AWS Management Console.
2. Navigate to the EC2 service.
3. Create and launch an EC2 instance by following the steps demonstrated in the Tutedude lecture.
4. Select Ubuntu as the operating system.

### Step 2: Configure the Security Group

1. Select the newly created EC2 instance.
2. Go to the **Security** tab.
3. Open the associated Security Group.
4. Click on **Edit Inbound Rules**.
5. Add the following inbound rules:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| Custom TCP | TCP | 5000 | 0.0.0.0/0 |
| Custom TCP | TCP | 3000 | 0.0.0.0/0 |

This allows access to the frontend and backend through their respective ports. For a production deployment, restrict access to trusted IP addresses.

### Step 3: Connect to the EC2 Instance Using SSH

Open the terminal in the directory containing your `.pem` key file.

Give the required permissions to the key:

```bash
chmod 400 course-jatin.pem
```

Connect to the EC2 instance:

```bash
ssh -i course-jatin.pem ubuntu@YOUR_PUBLIC_IP
```

Replace `YOUR_PUBLIC_IP` with the public IPv4 address of your EC2 instance.

After executing these commands, you will be connected to the EC2 instance through SSH.

### Step 4: Clone the GitHub Repository

Clone the project repository inside the EC2 instance:

```bash
git clone https://github.com/singhjatin3078-max/AWS_PRACTICE.git
```

Navigate to the project directory:

```bash
cd AWS_PRACTICE
```

### Step 5: Run the Backend

Open a separate terminal and connect to the same EC2 instance using the SSH commands mentioned above.

Navigate to the backend directory:

```bash
cd ~/AWS_PRACTICE/backend
```

Create a Python virtual environment:

```bash
python3 -m venv .venv
```

Activate the virtual environment:

```bash
source .venv/bin/activate
```

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Start the Flask backend:

```bash
python app.py
```

The backend will run on **Port 5000**.

### Step 6: Run the Frontend

Open another terminal and connect to the same EC2 instance using SSH.

Navigate to the frontend directory:

```bash
cd ~/AWS_PRACTICE/frontend
```

Install the required Node.js dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm start
```

The frontend will run on **Port 3000**.

## Step 7: Access the Application

Once both the frontend and backend are running, open the following URLs in your browser:

**Frontend:**

```text
http://YOUR_PUBLIC_IP:3000
```

**Backend:**

```text
http://YOUR_PUBLIC_IP:5000
```

**Backend Names API:**

```text
http://YOUR_PUBLIC_IP:5000/names
```

Replace `YOUR_PUBLIC_IP` with the public IPv4 address of your EC2 instance.

## Final Result

The full-stack application is successfully deployed on a single AWS EC2 instance. Users can enter their names through the frontend, the Flask backend stores them in a Python List, and the frontend displays the added names.

Both frontend and backend are accessible through their respective EC2 public IP and port numbers.
