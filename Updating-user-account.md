**Using httpie**

```bash
# changing first name
$ http PUT :3000/v1/users/john_doe [user][first_name]="Johny the Coolest" "Authorization: Bearer <jwt token>"
```

### Updating profile_pic or cover_pic

**Using curl**

```bash
# assuming image is in Documents folder
$ curl --include --request PUT http://localhost:3000/v1/users/john_doe
--form "user[profile_images]=@~/Documents/test.jpg"
-H "Authorization: Bearer <jwt token>"
```
Sample response:

```json
{
        "bio": "Laboriosam neque aut. Quibusdam voluptatem rerum. Quod optio ipsum.",
        "birthday": "1971-04-26",
        "cover_pic": "/rails/active_storage/blobs/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaEpJaWt4TWpRNFpEWXlNaTB6TnpnMkxUUTRaamd0WVRrNE5DMDRNVE0xWmpKaFpqUTRZV0VHT2daRlZBPT0iLCJleHAiOm51bGwsInB1ciI6ImJsb2JfaWQifX0=--c3a2c9c190a21fa526651dcfc717647ba472c6bf/kayi.jpg",
        "created_at": "2019-09-16T01:48:28.445Z",
        "email": "ryto@gmail.com",
        "first_name": "Ryto The Great",
        "gender": "male",
        "is_already_a_friend?": false,
        "friendship_id": null,
        "has_pending_request_to?": false,
        "has_pending_received_request_from?": false
}
```
