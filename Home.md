Welcome to the backendx wiki!

# test 
https://al-test.figmat.com


# login to test-host
ssh:22 al-test.figmat.com

# reset DB
```
sudo /opt/al/setup/reset-testdb
```

# prod to test migration
```
sudo /opt/al/setup/prod2testdb <admin-password>
```

# download DB
`curl -o al.db -u admin:admin https://al-test.figmat.com/admin/backup `

# create new school:
`curl -v -o adminPassword.json -u admin:admin -d @newschool.json https://al-test.figmat.com/admin/new-school`

newschool.json content:

`{"School":"PHS", "FirstName": "Jon", "LastName": "work", "Email": "jj@jj.com", "City": "Stockton", "Zip": 94556}`

# reset teacher/admin password:
`curl -v -o ps.json -u admin:admin -d @resetPassword.json https://al-test.figmat.com/admin/resetPassword`

resetPassword.json content:

`{"Email":"test@admin.com"}`

# add jobs:
`curl -v -u admin:admin -d @jobs.json https://al-test.figmat.com/admin/addJobs`

jobs.json content:

`[{"Title":"Teacher", "Pay":500, "Description": "work", "College": true}]`

# add events:
`curl -v -u admin:admin -d @events.json https://al-test.figmat.com/admin/addEvents`

events.json content:

`[{"Positive":false, "Description":"Car Accident"}]`

# add an admin:
`curl -v -u admin:admin -d @admin.json https://al-test.figmat.com/admin/addAdmin`

admin.json content:

`{"Email":"test@test.com", "SchoolId":"dkskdjs", "FirstName":"first", "LastName":"last"}`

# add an sysAdmin:
`curl -v -H "Content-Type: application/json" -o sysAdminKey.json -u admin:admin -d @sysAdmin.json localhost:5000/admin/new-sysadmin
`

sysAdmin.json content:

`{"Email":"aaa@aaa.com", "FirstName":"cc", "LastName":"cc", "PasswordSha":"pw123"}`

# seedDB(development only)
` cat events.json jobs.json | curl -u admin:admin -d @- localhost:5000/admin/seedDb`

# advance time 15 days(development only)
`curl -u admin:admin localhost:5000/admin/nextCollege`

# advance time 5 days(development only)
`curl -u admin:admin localhost:5000/admin/nextCareer`

# advance time 24 hours(development only)
`curl -u admin:admin localhost:5000/admin/nextDay`

# advance time 1 hour(development only)
`curl -u admin:admin localhost:5000/admin/nextHour`

# advance time 10 minutes(development only)
`curl -u admin:admin localhost:5000/admin/nextMinutes`

# reset clock to current time(development only)
`curl -u admin:admin localhost:5000/admin/resetClock`

# install upgrades
```
sudo apt upgrade
sudo shutdown -r now
```

# check logs:
runtime:

`tail -f /opt/al/test/logs/al.log `

analyze:

`less -f /opt/al/test/logs/al.log`


