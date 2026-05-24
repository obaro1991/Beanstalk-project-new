Beanstalk-project-new
/Beanstalk-project-new
/beanstalk project new.md

Preview

Code

Blame
Step-by-Step Documentation: Deploying a Node.js Express App to AWS Elastic Beanstalk
This guide explains how to create, run, and deploy a simple Node.js Express application using Amazon Web Services Elastic Beanstalk.

1. Project Overview
This project is a simple Node.js Express application that demonstrates:

Deploying applications to AWS Elastic Beanstalk
Running a web server
Health checks
Environment variables
Application scaling
Logging and monitoring
2. Prerequisites
Before starting, install the following:

Requirement	Purpose
Node.js 18+	JavaScript runtime
npm	Package manager
AWS Account	Cloud deployment
Useful links:

Node.js Official Website
AWS Signup
3. Project Structure
Your project folder should look like this:

eb-demo-app/

├── app.js
├── package.json
├── Procfile
└── README.md
File Explanation
File	Purpose
app.js	Main Express server
package.json	Dependencies and scripts
Procfile	Tells Elastic Beanstalk how to start the app
README.md	Project documentation
4. Create the Project
Step 4.1 — Create Project Folder
Open terminal or PowerShell:

mkdir eb-demo-app
cd eb-demo-app
Step 4.2 — Initialize Node.js Project
Run:

npm init -y
This creates:

package.json
5. Install Express
Run:

npm install express
This installs the Express framework.

6. Create the Express Application
Create a file named:

app.js
Add the following code:

const express = require('express');
const os = require('os');

const app = express();
const PORT = process.env.PORT || 8080;

app.get('/', (req, res) => {
  res.send(`
    <h1>Elastic Beanstalk Demo</h1>
    <p>Hostname: ${os.hostname()}</p>
    <p>Platform: ${os.platform()}</p>
  `);
});

app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
7. Update package.json
Ensure your package.json contains:

"scripts": {
  "start": "node app.js"
}
Elastic Beanstalk uses this script to start the application.

8. Create Procfile
Create a file named:

Procfile
Add:

web: npm start
Important Notes
File name must be exactly Procfile
No .txt extension
Capital P
9. Run the Application Locally
Install Dependencies
npm install
Start the Application
node app.js
Open in Browser
Visit:

http://localhost:8080
You should see your Express application running.

10. Prepare Application for Deployment
Elastic Beanstalk deploys ZIP packages.

Step 10.1 — Create ZIP File
Run:

zip -r eb-demo-app.zip app.js package.json Procfile
Windows ZIP Installation
If zip is unavailable on Windows:

Install Chocolatey:

Chocolatey Installation Guide

Then install zip:

choco install zip -y
Important
Do NOT include:

node_modules/
Elastic Beanstalk automatically runs:

npm install
during deployment.

11. Deploy to AWS Elastic Beanstalk
Open:

AWS Elastic Beanstalk Console

12. Create Elastic Beanstalk Application
Click:

Create Application
Fill in:

Setting	Value
Application Name	eb-demo-app
Platform	Node.js
Platform Branch	Amazon Linux
Environment Tier	Web server environment
13. Upload Application Code
Under:

Application Code
Choose:

Upload your code
Upload:

eb-demo-app.zip
14. Choose Environment Preset
Select:

Single instance (free tier eligible)
This keeps costs low for learning purposes.

15. Configure IAM Roles
Elastic Beanstalk requires AWS permissions.

Open:

AWS IAM Console

Required Roles
Role	Purpose
aws-elasticbeanstalk-service-role	Beanstalk service permissions
aws-elasticbeanstalk-ec2-role	EC2 instance permissions
Service Role Policies
Attach:

AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy
AWSElasticBeanstalkEnhancedHealth
EC2 Role Policy
Attach:

AWSElasticBeanstalkWebTier
16. Launch Environment
Click:

Submit
Elastic Beanstalk will:

Create EC2 instances
Configure networking
Install Node.js
Deploy the application
Start the server
Deployment usually takes:

3–5 minutes
17. Verify Deployment
When environment health becomes:

Green
the deployment succeeded.

Click the environment URL.

Example:

http://eb-demo-app.us-east-1.elasticbeanstalk.com
Your application should now be live.

18. Configure Health Checks
Health checks allow AWS to monitor your application.

Step 18.1 — Open Configuration
Go to:

Configuration → Instance traffic and scaling → Edit
Step 18.2 — Set Health Check Path
Under Processes:

Health check path = /health
Your application already contains:

app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});
AWS periodically checks this endpoint.

If it returns 200 OK, the application is healthy.

19. Deploy Application Updates
After modifying your code:

Step 19.1 — Recreate ZIP
zip -r eb-demo-app-v2.zip app.js package.json Procfile
Step 19.2 — Upload New Version
Inside Elastic Beanstalk:

Upload and Deploy
Set:

Version Label = v2
Click:

Deploy
Elastic Beanstalk updates the application automatically.

20. Environment Variables
Environment variables store configuration securely.

Example:

const apiKey = process.env.API_KEY;
Configure Environment Variables
Go to:

Configuration → Software → Environment Properties
Useful for:

API keys
Database URLs
JWT secrets
21. Scaling the Application
Elastic Beanstalk supports automatic scaling.

Go to:

Configuration → Capacity
You can:

Increase EC2 instances
Enable Auto Scaling
Configure Load Balancing
22. Viewing Logs
To troubleshoot application issues:

Go to:

Logs → Request Logs → Full Logs
Logs help identify:

Application errors
Deployment failures
npm install issues
Startup crashes
23. Add a Custom Domain
You can connect a custom domain using:

Route 53
GoDaddy
Cloudflare
For AWS DNS management:

Amazon Route 53

Typical Domain Setup
Buy a domain
Create hosted zone
Create CNAME or ALIAS record
Point domain to Elastic Beanstalk URL
24. Clean Up Resources
To avoid AWS charges:

Step 24.1 — Terminate Environment
Inside Elastic Beanstalk:

Actions → Terminate Environment
Confirm by typing the environment name.

Step 24.2 — Delete Application
After termination:

Applications → Delete Application
25. Technologies Used
Node.js
Express
Amazon Web Services Elastic Beanstalk
26. Key Concepts Learned
Concept	Explanation
Deployment	Uploading code to AWS
Health Checks	Monitoring application health
IAM Roles	AWS permissions
Environment Variables	Secure application configuration
Scaling	Handling increased traffic
Logging	Troubleshooting application issues
Step-by-Step Documentation: Deploying a Node.js Express App to AWS Elastic Beanstalk
This guide explains how to create, run, and deploy a simple Node.js Express application using Amazon Web Services Elastic Beanstalk.

1. Project Overview
This project is a simple Node.js Express application that demonstrates:

Deploying applications to AWS Elastic Beanstalk
Running a web server
Health checks
Environment variables
Application scaling
Logging and monitoring
2. Prerequisites
Before starting, install the following:

Requirement	Purpose
Node.js 18+	JavaScript runtime
npm	Package manager
AWS Account	Cloud deployment
Useful links:

Node.js Official Website
AWS Signup
3. Project Structure
Your project folder should look like this:

eb-demo-app/

├── app.js
├── package.json
├── Procfile
└── README.md
File Explanation
File	Purpose
app.js	Main Express server
package.json	Dependencies and scripts
Procfile	Tells Elastic Beanstalk how to start the app
README.md	Project documentation
4. Create the Project
Step 4.1 — Create Project Folder
Open terminal or PowerShell:

mkdir eb-demo-app
cd eb-demo-app
Step 4.2 — Initialize Node.js Project
Run:

npm init -y
This creates:

package.json
5. Install Express
Run:

npm install express
This installs the Express framework.

6. Create the Express Application
Create a file named:

app.js
Add the following code:

const express = require('express');
const os = require('os');

const app = express();
const PORT = process.env.PORT || 8080;

app.get('/', (req, res) => {
  res.send(`
    <h1>Elastic Beanstalk Demo</h1>
    <p>Hostname: ${os.hostname()}</p>
    <p>Platform: ${os.platform()}</p>
  `);
});

app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
7. Update package.json
Ensure your package.json contains:

"scripts": {
  "start": "node app.js"
}
Elastic Beanstalk uses this script to start the application.

8. Create Procfile
Create a file named:

Procfile
Add:

web: npm start
Important Notes
File name must be exactly Procfile
No .txt extension
Capital P
9. Run the Application Locally
Install Dependencies
npm install
Start the Application
node app.js
Open in Browser
Visit:

http://localhost:8080
You should see your Express application running.

10. Prepare Application for Deployment
Elastic Beanstalk deploys ZIP packages.

Step 10.1 — Create ZIP File
Run:

zip -r eb-demo-app.zip app.js package.json Procfile
Windows ZIP Installation
If zip is unavailable on Windows:

Install Chocolatey:

Chocolatey Installation Guide

Then install zip:

choco install zip -y
Important
Do NOT include:

node_modules/
Elastic Beanstalk automatically runs:

npm install
during deployment.

11. Deploy to AWS Elastic Beanstalk
Open:

AWS Elastic Beanstalk Console

12. Create Elastic Beanstalk Application
Click:

Create Application
Fill in:

Setting	Value
Application Name	eb-demo-app
Platform	Node.js
Platform Branch	Amazon Linux
Environment Tier	Web server environment
13. Upload Application Code
Under:

Application Code
Choose:

Upload your code
Upload:

eb-demo-app.zip
14. Choose Environment Preset
Select:

Single instance (free tier eligible)
This keeps costs low for learning purposes.

15. Configure IAM Roles
Elastic Beanstalk requires AWS permissions.

Open:

AWS IAM Console

Required Roles
Role	Purpose
aws-elasticbeanstalk-service-role	Beanstalk service permissions
aws-elasticbeanstalk-ec2-role	EC2 instance permissions
Service Role Policies
Attach:

AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy
AWSElasticBeanstalkEnhancedHealth
EC2 Role Policy
Attach:

AWSElasticBeanstalkWebTier
16. Launch Environment
Click:

Submit
Elastic Beanstalk will:

Create EC2 instances
Configure networking
Install Node.js
Deploy the application
Start the server
Deployment usually takes:

3–5 minutes
17. Verify Deployment
When environment health becomes:

Green
the deployment succeeded.

Click the environment URL.

Example:

http://eb-demo-app.us-east-1.elasticbeanstalk.com
Your application should now be live.

18. Configure Health Checks
Health checks allow AWS to monitor your application.

Step 18.1 — Open Configuration
Go to:

Configuration → Instance traffic and scaling → Edit
Step 18.2 — Set Health Check Path
Under Processes:

Health check path = /health
Your application already contains:

app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});
AWS periodically checks this endpoint.

If it returns 200 OK, the application is healthy.

19. Deploy Application Updates
After modifying your code:

Step 19.1 — Recreate ZIP
zip -r eb-demo-app-v2.zip app.js package.json Procfile
Step 19.2 — Upload New Version
Inside Elastic Beanstalk:

Upload and Deploy
Set:

Version Label = v2
Click:

Deploy
Elastic Beanstalk updates the application automatically.

20. Environment Variables
Environment variables store configuration securely.

Example:

const apiKey = process.env.API_KEY;
Configure Environment Variables
Go to:

Configuration → Software → Environment Properties
Useful for:

API keys
Database URLs
JWT secrets
21. Scaling the Application
Elastic Beanstalk supports automatic scaling.

Go to:

Configuration → Capacity
You can:

Increase EC2 instances
Enable Auto Scaling
Configure Load Balancing
22. Viewing Logs
To troubleshoot application issues:

Go to:

Logs → Request Logs → Full Logs
Logs help identify:

Application errors
Deployment failures
npm install issues
Startup crashes
23. Add a Custom Domain
You can connect a custom domain using:

Route 53
GoDaddy
Cloudflare
For AWS DNS management:

Amazon Route 53

Typical Domain Setup
Buy a domain
Create hosted zone
Create CNAME or ALIAS record
Point domain to Elastic Beanstalk URL
24. Clean Up Resources
To avoid AWS charges:

Step 24.1 — Terminate Environment
Inside Elastic Beanstalk:

Actions → Terminate Environment
Confirm by typing the environment name.

Step 24.2 — Delete Application
After termination:

Applications → Delete Application
25. Technologies Used
Node.js
Express
Amazon Web Services Elastic Beanstalk
26. Key Concepts Learned
Concept	Explanation
Deployment	Uploading code to AWS
Health Checks	Monitoring application health
IAM Roles	AWS permissions
Environment Variables	Secure application configuration
Scaling	Handling increased traffic
Logging	Troubleshooting application issues
27. Recommended Next Steps
After completing this project, try learning:

Amazon RDS databases
HTTPS and SSL certificates
Docker containers
CI/CD with GitHub Actions
CloudWatch monitoring
Auto Scaling groups
Load Balancers
.ebextensions configuration files
Official documentation:

AWS Elastic Beanstalk Documentation

Preview

Code

Blame
Step-by-Step Documentation: Deploying a Node.js Express App to AWS Elastic Beanstalk
This guide explains how to create, run, and deploy a simple Node.js Express application using Amazon Web Services Elastic Beanstalk.

1. Project Overview
This project is a simple Node.js Express application that demonstrates:

Deploying applications to AWS Elastic Beanstalk
Running a web server
Health checks
Environment variables
Application scaling
Logging and monitoring
2. Prerequisites
Before starting, install the following:

Requirement	Purpose
Node.js 18+	JavaScript runtime
npm	Package manager
AWS Account	Cloud deployment
Useful links:

Node.js Official Website
AWS Signup
3. Project Structure
Your project folder should look like this:

eb-demo-app/

├── app.js
├── package.json
├── Procfile
└── README.md
File Explanation
File	Purpose
app.js	Main Express server
package.json	Dependencies and scripts
Procfile	Tells Elastic Beanstalk how to start the app
README.md	Project documentation
4. Create the Project
Step 4.1 — Create Project Folder
Open terminal or PowerShell:

mkdir eb-demo-app
cd eb-demo-app
Step 4.2 — Initialize Node.js Project
Run:

npm init -y
This creates:

package.json
5. Install Express
Run:

npm install express
This installs the Express framework.

6. Create the Express Application
Create a file named:

app.js
Add the following code:

const express = require('express');
const os = require('os');

const app = express();
const PORT = process.env.PORT || 8080;

app.get('/', (req, res) => {
  res.send(`
    <h1>Elastic Beanstalk Demo</h1>
    <p>Hostname: ${os.hostname()}</p>
    <p>Platform: ${os.platform()}</p>
  `);
});

app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
7. Update package.json
Ensure your package.json contains:

"scripts": {
  "start": "node app.js"
}
Elastic Beanstalk uses this script to start the application.

8. Create Procfile
Create a file named:

Procfile
Add:

web: npm start
Important Notes
File name must be exactly Procfile
No .txt extension
Capital P
9. Run the Application Locally
Install Dependencies
npm install
Start the Application
node app.js
Open in Browser
Visit:

http://localhost:8080
You should see your Express application running.

10. Prepare Application for Deployment
Elastic Beanstalk deploys ZIP packages.

Step 10.1 — Create ZIP File
Run:

zip -r eb-demo-app.zip app.js package.json Procfile
Windows ZIP Installation
If zip is unavailable on Windows:

Install Chocolatey:

Chocolatey Installation Guide

Then install zip:

choco install zip -y
Important
Do NOT include:

node_modules/
Elastic Beanstalk automatically runs:

npm install
during deployment.

11. Deploy to AWS Elastic Beanstalk
Open:

AWS Elastic Beanstalk Console

12. Create Elastic Beanstalk Application
Click:

Create Application
Fill in:

Setting	Value
Application Name	eb-demo-app
Platform	Node.js
Platform Branch	Amazon Linux
Environment Tier	Web server environment
13. Upload Application Code
Under:

Application Code
Choose:

Upload your code
Upload:

eb-demo-app.zip
14. Choose Environment Preset
Select:

Single instance (free tier eligible)
This keeps costs low for learning purposes.

15. Configure IAM Roles
Elastic Beanstalk requires AWS permissions.

Open:

AWS IAM Console

Required Roles
Role	Purpose
aws-elasticbeanstalk-service-role	Beanstalk service permissions
aws-elasticbeanstalk-ec2-role	EC2 instance permissions
Service Role Policies
Attach:

AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy
AWSElasticBeanstalkEnhancedHealth
EC2 Role Policy
Attach:

AWSElasticBeanstalkWebTier
16. Launch Environment
Click:

Submit
Elastic Beanstalk will:

Create EC2 instances
Configure networking
Install Node.js
Deploy the application
Start the server
Deployment usually takes:

3–5 minutes
17. Verify Deployment
When environment health becomes:

Green
the deployment succeeded.

Click the environment URL.

Example:

http://eb-demo-app.us-east-1.elasticbeanstalk.com
Your application should now be live.

18. Configure Health Checks
Health checks allow AWS to monitor your application.

Step 18.1 — Open Configuration
Go to:

Configuration → Instance traffic and scaling → Edit
Step 18.2 — Set Health Check Path
Under Processes:

Health check path = /health
Your application already contains:

app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});
AWS periodically checks this endpoint.

If it returns 200 OK, the application is healthy.

19. Deploy Application Updates
After modifying your code:

Step 19.1 — Recreate ZIP
zip -r eb-demo-app-v2.zip app.js package.json Procfile
Step 19.2 — Upload New Version
Inside Elastic Beanstalk:

Upload and Deploy
Set:

Version Label = v2
Click:

Deploy
Elastic Beanstalk updates the application automatically.

20. Environment Variables
Environment variables store configuration securely.

Example:

const apiKey = process.env.API_KEY;
Configure Environment Variables
Go to:

Configuration → Software → Environment Properties
Useful for:

API keys
Database URLs
JWT secrets
21. Scaling the Application
Elastic Beanstalk supports automatic scaling.

Go to:

Configuration → Capacity
You can:

Increase EC2 instances
Enable Auto Scaling
Configure Load Balancing
22. Viewing Logs
To troubleshoot application issues:

Go to:

Logs → Request Logs → Full Logs
Logs help identify:

Application errors
Deployment failures
npm install issues
Startup crashes
23. Add a Custom Domain
You can connect a custom domain using:

Route 53
GoDaddy
Cloudflare
For AWS DNS management:

Amazon Route 53

Typical Domain Setup
Buy a domain
Create hosted zone
Create CNAME or ALIAS record
Point domain to Elastic Beanstalk URL
24. Clean Up Resources
To avoid AWS charges:

Step 24.1 — Terminate Environment
Inside Elastic Beanstalk:

Actions → Terminate Environment
Confirm by typing the environment name.

Step 24.2 — Delete Application
After termination:

Applications → Delete Application
25. Technologies Used
Node.js
Express
Amazon Web Services Elastic Beanstalk
26. Key Concepts Learned
Concept	Explanation
Deployment	Uploading code to AWS
Health Checks	Monitoring application health
IAM Roles	AWS permissions
Environment Variables	Secure application configuration
Scaling	Handling increased traffic
Logging	Troubleshooting application issues
Step-by-Step Documentation: Deploying a Node.js Express App to AWS Elastic Beanstalk
This guide explains how to create, run, and deploy a simple Node.js Express application using Amazon Web Services Elastic Beanstalk.

1. Project Overview
This project is a simple Node.js Express application that demonstrates:

Deploying applications to AWS Elastic Beanstalk
Running a web server
Health checks
Environment variables
Application scaling
Logging and monitoring
2. Prerequisites
Before starting, install the following:

Requirement	Purpose
Node.js 18+	JavaScript runtime
npm	Package manager
AWS Account	Cloud deployment
Useful links:

Node.js Official Website
AWS Signup
3. Project Structure
Your project folder should look like this:

eb-demo-app/

├── app.js
├── package.json
├── Procfile
└── README.md
File Explanation
File	Purpose
app.js	Main Express server
package.json	Dependencies and scripts
Procfile	Tells Elastic Beanstalk how to start the app
README.md	Project documentation
4. Create the Project
Step 4.1 — Create Project Folder
Open terminal or PowerShell:

mkdir eb-demo-app
cd eb-demo-app
Step 4.2 — Initialize Node.js Project
Run:

npm init -y
This creates:

package.json
5. Install Express
Run:

npm install express
This installs the Express framework.

6. Create the Express Application
Create a file named:

app.js
Add the following code:

const express = require('express');
const os = require('os');

const app = express();
const PORT = process.env.PORT || 8080;

app.get('/', (req, res) => {
  res.send(`
    <h1>Elastic Beanstalk Demo</h1>
    <p>Hostname: ${os.hostname()}</p>
    <p>Platform: ${os.platform()}</p>
  `);
});

app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
7. Update package.json
Ensure your package.json contains:

"scripts": {
  "start": "node app.js"
}
Elastic Beanstalk uses this script to start the application.

8. Create Procfile
Create a file named:

Procfile
Add:

web: npm start
Important Notes
File name must be exactly Procfile
No .txt extension
Capital P
9. Run the Application Locally
Install Dependencies
npm install
Start the Application
node app.js
Open in Browser
Visit:

http://localhost:8080
You should see your Express application running.

10. Prepare Application for Deployment
Elastic Beanstalk deploys ZIP packages.

Step 10.1 — Create ZIP File
Run:

zip -r eb-demo-app.zip app.js package.json Procfile
Windows ZIP Installation
If zip is unavailable on Windows:

Install Chocolatey:

Chocolatey Installation Guide

Then install zip:

choco install zip -y
Important
Do NOT include:

node_modules/
Elastic Beanstalk automatically runs:

npm install
during deployment.

11. Deploy to AWS Elastic Beanstalk
Open:

AWS Elastic Beanstalk Console

12. Create Elastic Beanstalk Application
Click:

Create Application
Fill in:

Setting	Value
Application Name	eb-demo-app
Platform	Node.js
Platform Branch	Amazon Linux
Environment Tier	Web server environment
13. Upload Application Code
Under:

Application Code
Choose:

Upload your code
Upload:

eb-demo-app.zip
14. Choose Environment Preset
Select:

Single instance (free tier eligible)
This keeps costs low for learning purposes.

15. Configure IAM Roles
Elastic Beanstalk requires AWS permissions.

Open:

AWS IAM Console

Required Roles
Role	Purpose
aws-elasticbeanstalk-service-role	Beanstalk service permissions
aws-elasticbeanstalk-ec2-role	EC2 instance permissions
Service Role Policies
Attach:

AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy
AWSElasticBeanstalkEnhancedHealth
EC2 Role Policy
Attach:

AWSElasticBeanstalkWebTier
16. Launch Environment
Click:

Submit
Elastic Beanstalk will:

Create EC2 instances
Configure networking
Install Node.js
Deploy the application
Start the server
Deployment usually takes:

3–5 minutes
17. Verify Deployment
When environment health becomes:

Green
the deployment succeeded.

Click the environment URL.

Example:

http://eb-demo-app.us-east-1.elasticbeanstalk.com
Your application should now be live.

18. Configure Health Checks
Health checks allow AWS to monitor your application.

Step 18.1 — Open Configuration
Go to:

Configuration → Instance traffic and scaling → Edit
Step 18.2 — Set Health Check Path
Under Processes:

Health check path = /health
Your application already contains:

app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});
AWS periodically checks this endpoint.

If it returns 200 OK, the application is healthy.

19. Deploy Application Updates
After modifying your code:

Step 19.1 — Recreate ZIP
zip -r eb-demo-app-v2.zip app.js package.json Procfile
Step 19.2 — Upload New Version
Inside Elastic Beanstalk:

Upload and Deploy
Set:

Version Label = v2
Click:

Deploy
Elastic Beanstalk updates the application automatically.

20. Environment Variables
Environment variables store configuration securely.

Example:

const apiKey = process.env.API_KEY;
Configure Environment Variables
Go to:

Configuration → Software → Environment Properties
Useful for:

API keys
Database URLs
JWT secrets
21. Scaling the Application
Elastic Beanstalk supports automatic scaling.

Go to:

Configuration → Capacity
You can:

Increase EC2 instances
Enable Auto Scaling
Configure Load Balancing
22. Viewing Logs
To troubleshoot application issues:

Go to:

Logs → Request Logs → Full Logs
Logs help identify:

Application errors
Deployment failures
npm install issues
Startup crashes
23. Add a Custom Domain
You can connect a custom domain using:

Route 53
GoDaddy
Cloudflare
For AWS DNS management:

Amazon Route 53

Typical Domain Setup
Buy a domain
Create hosted zone
Create CNAME or ALIAS record
Point domain to Elastic Beanstalk URL
24. Clean Up Resources
To avoid AWS charges:

Step 24.1 — Terminate Environment
Inside Elastic Beanstalk:

Actions → Terminate Environment
Confirm by typing the environment name.

Step 24.2 — Delete Application
After termination:

Applications → Delete Application
25. Technologies Used
Node.js
Express
Amazon Web Services Elastic Beanstalk
26. Key Concepts Learned
Concept	Explanation
Deployment	Uploading code to AWS
Health Checks	Monitoring application health
IAM Roles	AWS permissions
Environment Variables	Secure application configuration
Scaling	Handling increased traffic
Logging	Troubleshooting application issues
27. Recommended Next Steps
After completing this project, try learning:

Amazon RDS databases
HTTPS and SSL certificates
Docker containers
CI/CD with GitHub Actions
CloudWatch monitoring
Auto Scaling groups
Load Balancers
.ebextensions configuration files
Official documentation:

AWS Elastic Beanstalk Documentation
