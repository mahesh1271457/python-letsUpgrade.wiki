# **Project 1**
# **Do the project - Develop a cryptography app in python.**


# **Project 2**
# **Do the project - Guess the movie name in python.**
# **Project 3**
# **Do the project - Create an Instagram downloader as taught by sir using the command prompt and**
# **take a screenshot of the command prompt put in a document and upload.**


# **Project 4**
# **Do the project - Sending mail using Python**

   import smtplib

   s=smtplib.SMTP("smtp.gmail.com",587)

   s.starttls()

   s.login("maheshkumarpathi.1999@gmail.com","swo124ltkknarjxejzvn")

   msg=input("Enter your message here ")

   s.sendmail("maheshkmaheshkumarpathi.1999@gmail.com","maheshkumarpathi.19999@gmail.com",msg)

   s.quit()
