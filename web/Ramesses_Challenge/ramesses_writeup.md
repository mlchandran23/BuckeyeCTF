# Challenge: Ramesses
**CTF**: BuckeyeCTF 2025  
**Category**: Web  
**Difficulty**: Beginner  
**Date Solved**: Nov 9, 2025

## Challenge Description
Do you dare enter the tomb of Pharaoh Dave Ramesses?

## Solve
When looking at the main.py file, you can see the cookie: 
"cookie_data = {"name": name, "is_pharaoh": False}
 encoded = base64.b64encode(json.dumps(cookie_data).encode()).decode()"

From this, you can see that is_pharaoh is being set to False, and the cookie is encoded in base64. To solve this, you can set a curl statement by encoding "{"name": matt, "is_pharaoh": True}" such as:

curl -H "Cookie: session=eyJuYW1lIjogIm1hdHQiLCAiaXNfcGhhcmFvaCI6IHRydWV9" \     http://<url>/tomb

This will return the html file with the corresponding bctf{} flag. You can also change the cookie itself by using the inspect option in the browser.
