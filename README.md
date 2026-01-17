# AWS EC2 Windows Virtual Machine – RDP Connection Lab

## Objective

The purpose of this lab is to verify a running EC2 instance and successfully connect to a Windows virtual machine using Remote Desktop Protocol (RDP) through the AWS Management Console.

## Prerequisites

* An AWS account with access to the EC2 service
* A running Windows EC2 instance
* The private key (.pem) file associated with the instance
* An RDP client (such as Remote Desktop Connection)

## Lab Steps

### 1. Verify EC2 Instance Status

* Sign in to the AWS Management Console.
* Navigate to the **EC2 Dashboard**.
* Select the Windows EC2 instance.
* Confirm that the instance state is **Running**.
* Verify that both **Status Checks** have passed.

### 2. Connect to the Instance

* Select the running EC2 instance.
* Click **Connect**.
* Choose the **RDP Client** tab.
* Download the Remote Desktop file (.rdp).
* Open the downloaded RDP file using your RDP application.

### 3. Retrieve Administrator Password

* When prompted for credentials, return to the AWS Console.
* Click **Get password**.
* Upload the private key (.pem) file from your local system.
* Click **Decrypt Password**.
* Copy the decrypted administrator password.

### 4. Log In to the Windows VM

* Paste the decrypted password into the RDP login prompt.
* Confirm the connection.
* Allow the virtual machine to complete its initial configuration.

## Result

* Successfully connected to a Windows EC2 instance using RDP.
* A fully functional Windows Virtual Machine is now accessible.

## Conclusion

This lab demonstrated how to verify EC2 instance health, securely retrieve Windows credentials, and establish a remote desktop connection to a Windows-based EC2 virtual machine using AWS.


