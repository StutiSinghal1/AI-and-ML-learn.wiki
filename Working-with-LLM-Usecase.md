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
Anthropic : Claude :: OpenAI : GPT
Why enterprises use Anthropic (along with OpenAI)

Many enterprises don’t rely on just one LLM. They use both OpenAI and Anthropic because:

1. Reliability & fallback

If GPT fails or times out → use Claude

Your system
   ↓
Enterprise Proxy Server
   ↓
OpenAI (GPT models) OR Anthropic (Claude models)

The Story: “Trying Many Smart Robots Until One Answers”

Imagine you are asking a question, but you have many smart robots 🤖🤖🤖
Some are sleepy, some are busy, some don’t answer.

So you say:

“If one robot doesn’t answer, I’ll ask another!”

That’s exactly what this code does.

1. The list of backup robots 🧠
CLAUDE_FALLBACKS = ["Claude-4-Opus", "Claude-3.7-Sonnet", "Claude-4-Sonnet"]


👉 This is a backup list.

If one robot is busy, we try:

Claude-4-Opus

Claude-3.7-Sonnet

Claude-4-Sonnet

Like backup batteries 🔋

2. A helper that talks to one robot at a time 🤖
def _call_chat_model(...)


Think of this function as:

“Ask ONE robot nicely and get its answer.”

What do we give the robot?
model=model,
messages=messages,
max_tokens=max_tokens,
temperature=0,
stream=False,


👶 Child version:

model → which robot

messages → what we say

max_tokens → how long the answer can be

temperature = 0 → don’t be silly, be serious

stream = False → answer all at once

Show our bracelet 🎫 (authorization)
extra_headers=provide_bearer_token()


👉 This is showing:

“See? I’m allowed to talk to you.”

Add tracking sticker 🏷️
extra_body=extra_body


👉 So adults can later see:

“Who asked what?”

3. Decide how the answer should look 📦
If we want a special format:
if response_format is not None:


👉 We tell the robot:

“Answer like THIS exactly.”

If we want JSON 🧩
elif expect_json:
    kwargs["response_format"] = {"type": "json_object"}


👉 That means:

“Answer like a neat LEGO box, not messy words.”

4. Ask the robot the question 🗣️
resp = client.chat.completions.create(**kwargs)


👉 The robot thinks 🤔 and replies.

Take only the answer ✂️
content = resp.choices[0].message.content
return (content or "").strip()


👉 We:

Ignore extra stuff

Keep only the clean answer

5. Now the BIG MAGIC: trying many robots 🪄
def call_with_api_fallback(...)


This function says:

“I don’t care WHO answers, someone MUST answer!”

6. Try Robot #1 🥇 (GPT-4.1)
try:
    return _call_chat_model("gpt-4.1", ...)


👉 Ask the smartest robot first.

7. If it fails… try Robot #2 🥈 (GPT-4o)
except Exception as e1:
    logging.info("gpt-4.1 failed...")


👉 If robot #1 is asleep 😴
Ask the next one.

8. If that also fails… try the Claude robots 🥉
for mdl in CLAUDE_FALLBACKS:


👉 Go through the backup list one by one:

Claude-4-Opus

Claude-3.7-Sonnet

Claude-4-Sonnet

If one answers → stop immediately 🛑
return _call_chat_model(mdl, ...)


👉 As soon as one robot talks:

“Yay! We’re done!”

9. If ALL robots fail 😢
logging.error("All models failed.")
return ""


👉 Then we sadly say:

“Nobody answered today.”

# **Define structure in whcih LLM should respond to us**
<img width="692" height="692" alt="image" src="https://github.com/user-attachments/assets/f2e2180b-a573-4df0-8072-cd7d55d581ca" />
<img width="575" height="452" alt="image" src="https://github.com/user-attachments/assets/b78a7143-cfce-4242-b7b7-65e60f5c3880" />
<img width="1097" height="652" alt="image" src="https://github.com/user-attachments/assets/808be8e4-4731-4678-a929-db9cf31b9fd5" />
<img width="853" height="555" alt="image" src="https://github.com/user-attachments/assets/2874e275-ee0c-4c60-a14e-b10f8a476243" />
<img width="927" height="642" alt="image" src="https://github.com/user-attachments/assets/a4489a42-d22f-4852-bf48-0c2e038034bb" />
<img width="601" height="117" alt="image" src="https://github.com/user-attachments/assets/4408f7da-bd37-49f9-84ed-fa993f5ca27a" />
<img width="1232" height="593" alt="image" src="https://github.com/user-attachments/assets/ff69bd93-4bc6-41bd-b7ae-4e3d0bee52c1" />
All info in excel and then write back to udh for dashboard

<img width="916" height="837" alt="image" src="https://github.com/user-attachments/assets/e2515a98-c97b-4553-a311-f17d9d9c2324" />
<img width="721" height="745" alt="image" src="https://github.com/user-attachments/assets/8fa2b272-79e8-4a50-bc0c-beae0fecc036" />

