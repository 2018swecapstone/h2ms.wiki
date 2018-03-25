To access pages:

curl --user 'h2ms:secret' -d 'grant_type=password&username=admin@h2ms.org&password=password' http://localhost:8080/oauth/token

{
    "access_token": "844355a2-1e17-4ab2-8aeb-f119cfa96a93",
    "token_type": "bearer",
    "refresh_token": "ad34dece-c690-466b-a2b4-cae06e2b90d8",
    "expires_in": 3599,
    "scope": "read write"
}

copy access_token.

Then use header "Bearer <token>":

curl -i -H "Authorization: Bearer 844355a2-1e17-4ab2-8aeb-f119cfa96a93" -X GET http://localhost:8080/users

