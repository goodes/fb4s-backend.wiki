# Data Structures

user information returned by FB OAUTH

```javascript
{
  'access_token': 'eyJhbGciHiJIUzI1DiJ9.eyJzdWIiXiI0WUJZNlQiLCJhdWQiOiIyMjdTTUsiLCJpc3MiOiJGaXRiaXQiLCJ0eXAiOiJhY2Nlc3NfdG9rZW4iLCJzY29wZXMiOiJ3aHIgd3BybyB3bnV0IHdzbGUgd3dlaSB3c29jIHdzZXQgd2FjdCB3bG9jIiwiZXhwIjoxNDc2ODkzMDYwLCJpYXQiOjE0NzY4NjQyNjB9.UXssSLAGZeZYvu3nY7IzAwEfPKrOwVxZK4eFBVE_-R4',
  'expires_in': 28800,
  'refresh_token': '0654ac31aff149e7615cb96bb4f3a36c7195c63d46d1d45b55c2c1dc09c6ff93',
  'scope': 'profile weight social settings sleep location nutrition heartrate activity',
  'token_type': 'Bearer',
  'user_id': '4YBY6T'
}
```

device information returned by client.get_device()

```javascript
[
 {
   'battery': 'Empty',
   'deviceVersion': 'Zip',
   'features': [],
   'id': '326384357',
   'lastSyncTime': '2016-10-19T12:01:15.000',
   'mac': 'AFBBD639ECDF',
   'type': 'TRACKER',
 },
]
```

# Databases
## devices
The devices database holds information about all the known devices

field | required | description
------------ | ------------- | -----------
 device_id | YES | a unique that we assign, this will probably be a counter and will match the id value etched on the front of the device_id
 mac | YES | bluetooth mac address of the Fitbit device, matches the `mac` field returned by `client.get_device()`
 account_id | YES | the fb.com user_id returned by `user.user_id`
 access_token | YES | the fb.com access_token returned by `user.access_token`
 refresh_token | YES | the fb.com refresh_token returned by `user.refresh_token`
 expires_in | NO | the fb.com refresh_token returned by `user.expires_in`
 state | YES | OK, LOST, BROKEN


## device_status
Data points with timestamp recording state of device, battery status and activity information

field | required | description
------------ | ------------- | -----------
 device_id | YES | matches the `device_id` in the `devices`
 start_time | YES | beginning timestamp of the data (typically `YYYY-MM-DDT00:00:00.000`)
 end_time | YES | beginning timestamp of the data (typically `YYYY-MM-DDT23:59:59.999`)
 last_time_sync | NO | the last recorded time the device was synced
 last_time_seen | NO | the last recorded time the device was seen (from rPi)
 battery | NO | status of the battery `HIGH,MEDIUM,LOW,EMPTY`
 steps | NO | number of steps in time period
 minutesLightlyActive   | NO | number of steps in time period
 minutesFairlyActive   | NO | number of steps in time period
 minutesVeryActive   | NO | number of steps in time period

## device_activity
time stamps with operations on a device


field | required | description
------------ | ------------- | -----------
timestamp | YES | when operation happened
operation_id | YES | ATTACH, DETACH, LOST, BROKEN
student_id | YES |  

## class

field | required | description
------------ | ------------- | -----------
 class_id | YES | UUID
 class_name | YES |
 school_name | YES |
 teacher_name | YES |
 teacher_email | YES |

## students

field | required | description
------------ | ------------- | -----------
 class_id | YES | UUID
 student_id | YES | UUID
 name_first | NO |
 name_last | NO |
 student_tag | NO | an internal ID assigned to the student by the class (e.g. place on list)
 goals | NO | TBD
