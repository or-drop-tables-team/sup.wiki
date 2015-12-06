Crypto! We're going to secure with public key encryption and SSL. First we need a certificate. Here's how to make one (and how the example cert we have in this repo was made).

    sjarvis@LP-SJARVIS-OSX ~/dev/worksp...sup/server/keys $ keytool -genkey -alias supcert -keyalg RSA -keystore supcertstore.jks -keysize 2048
    Enter keystore password:  
    Re-enter new password: 
    What is your first and last name?
      [Unknown]:  or-drop-tables
    What is the name of your organizational unit?
      [Unknown]:  cs673
    What is the name of your organization?
      [Unknown]:  BU
    What is the name of your City or Locality?
      [Unknown]:  Boston
    What is the name of your State or Province?
      [Unknown]:  MA
    What is the two-letter country code for this unit?
      [Unknown]:  US
    Is CN=or-drop-tables, OU=cs673, O=BU, L=Boston, ST=MA, C=US correct?
      [no]:  yes

    Enter key password for <supcert>
	    (RETURN if same as keystore password):  
