## Welcome to the rails-2-factor-auth wiki!

### How it works?

#### Step 1: Login User
After creating your account via signup (link given at bottom to registration) you can directly login account from below screen.
![](https://github.com/TecOrb-Developers/rails-2-factor-auth/blob/main/app/assets/images/tecorb-2fl-1.png)
#### Step 2: Dashboard access
After successful login you will be redirected to the dashboard. From here you can directly enable Two-Factor login for your account.
![](https://github.com/TecOrb-Developers/rails-2-factor-auth/blob/main/app/assets/images/tecorb-2fl-2.png)
#### Step 3: Enable Two-Factor Login via QR Code.
You would need an **OTP compatible app** (such as Google Authenticator- [Playstore](https://play.google.com/store/search?q=google+authenticator&c=apps&hl=en_IN&gl=US) / [Appstore](https://apps.apple.com/us/app/google-authenticator/id388497605) or Authy [Playstore](https://play.google.com/store/search?q=authy&c=apps&hl=en_IN&gl=US) / [Appstore](https://apps.apple.com/us/app/twilio-authy/id494168017)).

You can scan the QR code to get the OTP from Authenticator app.
![](https://github.com/TecOrb-Developers/rails-2-factor-auth/blob/main/app/assets/images/tecorb-2fl-3.png)

#### Step 4: Two-Factor login with OTP
After enabled Two-Factor login try to re-login your account. You will ask to enter OTP at the time of login
![](https://github.com/TecOrb-Developers/rails-2-factor-auth/blob/main/app/assets/images/tecorb-2fl-4.png)

Logout and re-login again
![](https://github.com/TecOrb-Developers/rails-2-factor-auth/blob/main/app/assets/images/tecorb-2fl-1.png)

#### Step 5: Confirm Two-Factor login via OTP 
Open your **OTP compatible app** (such as Google Authenticator- [Playstore](https://play.google.com/store/search?q=google+authenticator&c=apps&hl=en_IN&gl=US) / [Appstore](https://apps.apple.com/us/app/google-authenticator/id388497605) or Authy [Playstore](https://play.google.com/store/search?q=authy&c=apps&hl=en_IN&gl=US) / [Appstore](https://apps.apple.com/us/app/twilio-authy/id494168017)). from which you had enabled the Two-Factor login for your account and enter OTP here.
![](https://github.com/TecOrb-Developers/rails-2-factor-auth/blob/main/app/assets/images/tecorb-2fl-5.png)

#### Step 6: Two-Factor login success
Now you have logged-in successfully and will be ask OTP every time of login until you will not disabled Two-Factor login from your account.
You can directly disabled this by clicking on below red button.
![](https://github.com/TecOrb-Developers/rails-2-factor-auth/blob/main/app/assets/images/tecorb-2fl-6.png)