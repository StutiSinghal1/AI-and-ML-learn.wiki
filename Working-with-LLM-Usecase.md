<img width="932" height="595" alt="image" src="https://github.com/user-attachments/assets/91e28475-aaa5-4d0a-b122-fc0fde10943d" />
1. First, we open our toy box 🧰 (AWS session)
session = boto3.Session()
secrets_manager_client = session.client('secretsmanager')


👉 This is like saying:

“Hey AWS, open my secret locker.”

AWS is the place where secret passwords are kept safely.

2. We take out the secret key 🔑 (but don’t show it!)
openai_secret_values = json.loads(
    secrets_manager_client.get_secret_value(
        SecretId="bos-oosmap-test-proxy-service-api-key"
    )["SecretString"]
)


👉 Translation for a child:

There is a magic key stored safely

We never write it on paper

We just borrow it quietly

This key proves:

“Yes, I’m allowed to talk to the proxy.”

3. We remember the key 🗝️
api_key = openai_secret_values["key"]


👉 Now we’re holding the key (but still hiding it).

4. We write down where the trusted adult lives 🏠
proxy_url = "https://mars-llm-proxy-dev.ual.com/"
token_endpoint = "generatetoken"


👉 This is like knowing:

The adult’s house address

The doorbell button

5. We ask the adult for a temporary pass 🎫
def provide_bearer_token():


👉 This function is like saying:

“Please give me a short-lived pass so I can talk to the robot.”

Inside that function 👇
response = requests.post(
    url=f"{proxy_url}{token_endpoint}",
    json={"key": f"{api_key}"},
    verify=False,
)


👉 Translation:

We knock on the proxy’s door 🚪

Show our secret key 🔑

Ask for a temporary bracelet 🎟️

bearer_token = response.json()["access_token"]
return {"Authorization": f"Bearer {bearer_token}"}


👉 The proxy gives us:

A bracelet (token)

That expires soon

Safe to use

This bracelet says:

“This person is allowed to talk to AI.”

6. Trick the AI library (don’t worry, it’s on purpose 😄)
os.environ["OPENAI_BASE_URL"] = OPENAI_BASE_URL
os.environ["OPENAI_API_KEY"] = "dummy_api_key"
os.environ["OPENAI_API_VERSION"] = "dummy_api_version"


👉 The OpenAI library normally wants:

A real OpenAI key

But here we say:

“Relax, you don’t need the real key.
We’re going through the proxy.”

So we give it fake values 🤫
The real security happens elsewhere.

7. Create a special phone 📞 (HTTP client)
httpx_client = httpx.Client(http2=True, verify=False)


👉 This is a fast and secure phone to talk through:

Supports modern language (HTTP/2)

Goes through the proxy

8. Add extra notes 📝 (for tracking)
extra_body = {"extra_body": {"trace_data": {"session_id": "1234"}}}


👉 This is like writing:

“This message belongs to session 1234”

Helpful for:

Debugging

Logs

Audits

9. Finally… create the AI helper 🤖
client = OpenAI(http_client=httpx_client)


👉 Now we have:

An AI helper

That never talks directly to OpenAI

Always goes through the trusted adult (proxy)
<img width="917" height="630" alt="image" src="https://github.com/user-attachments/assets/799ae101-310b-47a0-932a-0ddffdac3cce" />
<html>
<body>
<!--StartFragment--><h2 data-start="1886" data-end="1906">Simple comparison</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Company | Model | Known for
-- | -- | --
OpenAI | GPT-4 / GPT-4o | Speed, general intelligence
Anthropic | Claude 3.x | Reasoning, long context, safety
Google | Gemini | Multimodal, search integration

</div></div><!--EndFragment-->
</body>
</html>