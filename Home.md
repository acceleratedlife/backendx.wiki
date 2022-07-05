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

# install upgrades
```
sudo apt upgrade
sudo shutdown -r now
```