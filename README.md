# Enable MFA on AWS Account

## Objective

This lab turns on multi-factor authentication (MFA) for the root user of an AWS account. Once it is on, signing in requires a one-time code from an authenticator app in addition to the password. The project matters because a stolen password alone should not be enough to take over a cloud account that controls real resources.

## Skills Learned

- Navigating the AWS Management Console and the IAM dashboard
- Reading IAM security recommendations and acting on one for the root user
- Creating a virtual MFA device with a device name and an authenticator app type
- Linking an authenticator app to AWS by scanning a QR code
- Verifying a new MFA device with two consecutive codes
- Confirming MFA status on the security credentials page

## Tools Used

- AWS Management Console
- AWS Identity and Access Management (IAM)
- Duo Mobile (authenticator app used to generate the MFA codes)

## Steps

### Step 1: Logging into the AWS Console

I signed in to the AWS Management Console with my account credentials. The console home page opened.

![Ref 1: AWS Console home page after sign-in](images/ref1.png)
*Ref 1: AWS Management Console home page after signing in.*

### Step 2 and 3: Opening IAM and Starting MFA Setup

I opened the Security, Identity, and Compliance section and chose IAM. The IAM dashboard listed a security recommendation to add MFA for the root user. I clicked the Add MFA button to begin setting up multi-factor authentication.

![Ref 2: IAM dashboard with the Add MFA for root user recommendation](images/ref2.png)
*Ref 2: IAM dashboard showing the security recommendation to add MFA for the root user.*

### Step 4: Selecting the MFA Device Type

The Select MFA device page opened. It asked me for a device name and the type of device to use.

![Ref 3: Select MFA device page with an empty device name field](images/ref3.png)
*Ref 3: Select MFA device page, before a device name is entered. Passkey or security key is the default option.*

### Step 4 and 5: Naming the Device and Choosing Authenticator App

I entered a name for the MFA device and selected Authenticator app as the device type. Then I clicked Next to continue.

![Ref 4: Device name entered and Authenticator app selected](images/ref4.png)
*Ref 4: Device name field filled in, with Authenticator app selected as the MFA device type.*

### Step 6 and 7: Scanning the QR Code with Duo Mobile

AWS displayed a QR code for the authenticator app. I opened Duo Mobile on my phone, added a new device, and scanned the QR code to link it to my AWS account. Then I entered two consecutive codes from the app to verify the device. The QR code screenshot is not included in this repository because it holds the device's secret.

### Step 8: MFA Successfully Enabled

After I entered two MFA codes and clicked Add MFA, AWS displayed the banner "MFA device assigned," which confirmed the setup was complete.

![Ref 5: Security credentials page with the MFA device assigned banner](images/ref5.png)
*Ref 5: Security credentials page with the MFA device assigned banner and the account details.*

### Confirming the MFA Device Was Added

I scrolled down on the security credentials page and confirmed that the new virtual MFA device was listed under Multi-factor authentication (MFA). The list showed that the device was created and linked to the root account.

![Ref 6: Multi-factor authentication list showing the new virtual MFA device](images/ref6.png)
*Ref 6: Multi-factor authentication section listing the new virtual MFA device, with its type, identifier, and creation date.*

## Lessons Learned

- The IAM dashboard flagged the missing MFA on the root user as a security recommendation, so checking that page is a quick way to find gaps.
- A virtual MFA app adds a second factor that works without buying a hardware key.
- The two-code check confirms that the phone and AWS are synchronized before the device is saved.
- Anyone who has the QR code or the secret behind it can generate the same codes, so that screen should be kept private.
