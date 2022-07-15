Welcome to the backendx wiki!

# test 
https://al-test.figmat.com


# login to test-host
ssh:22 al-test.figmat.com

# reset DB
```
rm /opt/al/test/al.db
sudo service al-test restart
```

# download DB
`curl -o al.db -u admin:admin https://al-test.figmat.com/admin/backup `

# create new school:
`curl -v -u admin:admin -d @newschool.json https://al-test.figmat.com/admin/new-school`

newschool.json content:

`{"School":"PHS", "FirstName": "Jon", "LastName": "work", "Email": "jj@jj.com", "City": "Stockton", "Zip": 94556}`

# reset teacher/admin password:
`curl -v -o ps.json -u admin:admin -d @newschool.json https://al-test.figmat.com/admin/resetPassword`

resetPassword.json content:

`{"Email":"test@admin.com"}`

# add a job:
`curl -v -u admin:admin -d @newschool.json https://al-test.figmat.com/admin/jobDetails`

job.json content:

`{"Title":"test@admin.com", "Pay":500, "Description": "work", "College": true}`

# add an event:
`curl -v -u admin:admin -d @newschool.json https://al-test.figmat.com/admin/eventDetails`

event.json content:

`{"Positive":true, "Description":"Car Accident"}`

# install upgrades
```
sudo apt upgrade
sudo shutdown -r now
```