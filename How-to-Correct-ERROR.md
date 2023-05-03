# ERROR 1
_**I'm sorry, but you have already used all your API Tokens.**_

![image](https://user-images.githubusercontent.com/85490820/235892365-06f29931-9334-47aa-b358-55093a777202.png)

Meaning:
This error means that your OpenAI account does not have enough tokens to process the request. The problem occurs when your account's token balance reaches 0.

Correction:
To fix this error, you need to reload your OpenAI account. To do so, follow the steps below.

**1.** Log in to your account and go to the token usage page (https://platform.openai.com/account/usage) to check if you have enough tokens left. Each request uses a maximum of 50 tokens.

![image](https://user-images.githubusercontent.com/85490820/235891067-a1762efc-e356-4475-b1eb-242aefe558df.png)

**2. ** If you don't have enough tokens left, replenish your account from the billing overview page (https://platform.openai.com/account/billing/overview).

![image](https://user-images.githubusercontent.com/85490820/235891669-e5e48ec1-023d-4cf0-a326-14bc9cf7d75b.png)

# ERROR 2
_**I'm sorry, but I'm having trouble with your API key. Are you sure you've registered it in the right place and that it's valid?**_
![image](https://user-images.githubusercontent.com/85490820/235892455-79f74cf1-a0c2-4fae-9400-b878d4cef74b.png)

Meaning:
This error means that there is a problem with the API key, which may be incorrect or not entered properly in the code.

Correction:
1. Verify that the API key is registered in the correct location in the code, which should be on line 20.

**BEFORE**

![image](https://user-images.githubusercontent.com/85490820/235893241-5dc181d4-57ac-4d87-8e2a-089265aba696.png)

**AFTER**

![image](https://user-images.githubusercontent.com/85490820/235905001-8c28f421-5447-4fea-a5e3-b03e57babcff.png)

2. If the key is correctly placed but the error still persists, try resetting it. To do this, go to https://platform.openai.com/account/api-keys, then click "+ Create new secret key".

![image](https://user-images.githubusercontent.com/85490820/235902922-17d14424-ac56-48d2-a633-18374810abb3.png)

3. Name your key (1) and create it (2).

![image](https://user-images.githubusercontent.com/85490820/235903384-5874be85-73fb-4c5c-8cdb-3152ba135fea.png)

4. Copy the key (1), click "Done" (2), and finally, replace the old key in the code with the new one.
![image](https://user-images.githubusercontent.com/85490820/235904309-99e71225-c462-4da8-8dae-01b070ed8957.png)
