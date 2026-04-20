# Get Authentication Token ##

Retrieves a unique access token for the seller. This token is required to authenticate and map seller data in all subsequent marketplace API requests.

> 🔒 **Authorization:** No prior token is required to call this endpoint.

**HTTP Request**  
`GET` `https://{MarketplaceBaseUrl}/authToken`

---

## 📥 Request Information ##

### Query Parameters ###
| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `username` | `string` | **Yes** | The registered seller username. |
| `password` | `string` | **Yes** | The seller password. *Must be URL-encoded.* |

### Example cURL Request ###
```bash
curl --location --request GET 'https://api.marketplace.com/authToken?username=abc&password=123' \
--header 'Accept: application/json'
```

---
## 📤 Response Information ##

Upon a successful request, the API returns a 200 OK status with the accessToken.
<br>
<br>
💡 **Usage Note: Pass the accessToken in the Header as apiKey: {accessToken} for all future requests (e.g., Get Products API).**<br>
Response Schema
Property	Type	Presence	Description
status	string	Always	Indicates success or failure. Allowable values: SUCCESS, FAILED.
accessToken	string	If Success	The unique authorization token for the seller.
Example Response (200 OK)

---
code
``` bash
JSON
{
   "status": "SUCCESS",
   "accessToken": "as23djaexnsnJsnJSW34snapl"
}
```

---
<summary><b>View Error Response (401 Unauthorized)</b></summary>

<details>

JSON
```
{
   "status": "FAILED",
   "error_code": "AUTH_001",
   "message": "Invalid username or password"
}
```
</details>


---
<br>

## ⚠️ Error Codes ##
<br>
If the request fails, check the error code against the table below Mentioned.

| HTTP Status | Error Code | Description | Troubleshooting |
| :---        | :---       | :---        | :---          |
| 400         |	REQ_001  | Missing Parameter | Ensure both username and password are passed.|
| 401	        |AUTH_001	   | Invalid Credentials | Check for typos in the username or password.|
