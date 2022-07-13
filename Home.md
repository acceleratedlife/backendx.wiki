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

`{"school":"School name","firstname":"test","lastname":"test","email":"test@email.com"}`


# install upgrades
```
sudo apt upgrade
sudo shutdown -r now
```