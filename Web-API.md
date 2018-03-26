# Web API

* The could be used as your own repository of games.
* Login/Register

The default api is [https://sudo.root3287.site/api](https://sudo.root3287.site/api) the data return is a json format.

## Create Users
Method: `POST`

URL: `/register`

Body:
```json
{
    "users": [
        {
            "username": "username",
            "password": "password",
            "password_conf": "password",
            "email": "user@test.com",
        },
    ],
}
```

Return: 
```json
{
"status":200
}
```

## Login

Method: `POST`

URL: `/login`

Body:
```json
{
    "user":{
        "username":"user",
        "password":"password"
    },
}
```

Return:
```json
{
    "status": 200,
    "token": "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
}
```

