TASK : 
Humne ek application create ki hai jisme frontend par user apna naam enter karega aur added names usi frontend page par display honge.
Backend mein Python List ka use kiya hai, jisme frontend se receive hone wale names store hote rahenge.
Humein is application ko AWS EC2 ke ek single instance par deploy karna hai.
Docker frontend backend ki alg files bna and dockercompowse.yaml alg se bana 

NOTE : 5000 Backend port and /5000/names for names in backend
     : 3000 FRontend port


STEPS :
1)AWS EC2 INSTANCE BNA LE TUTETUDE WALE SIR KI CREATION EC2 SE 

2)LAUNCH INSTACE KARO AND THEN USS INSTANCE PAR TICK MARK KARKE SECURITY GROUP ME JAAU AND EDIT INBOUND RULES ME BACKEND (5000) AND FRONTEND (3000) DAAL DO AND ALOOW ALL IP ADRESS KAR LENA

3)NOW JIS FOLDER ME .PEM FILE HAI USME GHUS JAO AND USE THESE COMMADS :

A)chmod 400 course-jatin.pem
B)ssh -i course-jatin.pem ubuntu@YOUR_PUBLIC_IP

IN DONO COMMAD SE HAM EC2 SERVER K BASH ME GHUS JAYNGE
THEN GIT CLONE SE USS SYSTEM ME VO CODE DAAL LENA 

4)AB SAME 2 TERMNIAL KHOL LO UPAR WALE DONO COMMANDS SE EK FRONTEND AND EK BACKEND AND YE COMMANDS CHLAA DO 

1. Backend – Flask (Port 5000)
cd ~/AWS_PRACTICE/backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py

2. Frontend -Express (Port 3000)
cd ~/AWS_PRACTICE/frontend
npm install
npm start

now open the http://ec2_server_ka_ip_address:3000 for frontend  , http://ec2_server_ka_ip_address:5000 for backend
