## Lab: Strands Agents, Amazon Bedrock AgentCore, Agent Squad

This repo is a working version of **Lab: Strands Agents, Amazon Bedrock AgentCore, Agent Squad** from [Ultimate AWS Certified Generative AI Developer - Professional](https://www.udemy.com/course/ultimate-aws-certified-generative-ai-developer-professional/) on Udemy, by Stéphane Maarek and Frank Kane. If you haven't taken the course, it's also a working example of a Strands agent with tools, deployed to Amazon Bedrock AgentCore and orchestrated with Agent Squad.

If you're taking the course, the lab doesn't work as shown in the video, because the tooling has been updated since it was recorded. This repo has a fix for every issue I ran into while running the lab.

Date: December 2026

---

### What are we building?

We'll build 3 things:

A. Strands agent with the following tools:

	- Calculator
	- Clock
	- And a custom "count keywords" tool

B. Strands agent deployed through AgentCore

C. Strands agent orchestrated with Agent Squad
	- Routes appropriate queries to Strands, everything else to a generic LLM

| Part | Files |
|---|---|
| A | `strandsagent.py` |
| B | `BedrockAgentCoreApp/` (deployed with the AgentCore CLI). `agentcore.py` is an earlier, hand-written AgentCore entrypoint for the part A agent that you can run locally. |
| C | `squad_demo.py` (imports the agent from `strandsagent.py`) |

`Dockerfile` packages `agentcore.py` as a container image, if you want to try deploying with a container instead of the CLI's zip upload. AgentCore Runtime expects ARM64 images. Part B doesn't use it.

Parts A, B and C use Amazon Nova Lite on Bedrock in `us-east-1`. Part C also uses Amazon Nova Micro to decide which agent gets each message.

---

### What you need

- An AWS account where you can use Amazon Nova Lite and Amazon Nova Micro on Bedrock in `us-east-1`
- Python 3.11 or newer (`agent-squad` needs 3.11)
- Node.js 20.12 or newer. The AgentCore CLI is a JavaScript program, so you need Node even though everything you write here is Python.
- [uv](https://docs.astral.sh/uv/). The CLI uses it to package the Python agent.
- The [AWS CLI](https://aws.amazon.com/cli/), for the bootstrap check in Part B
- Admin access once, to bootstrap CDK ([fix 3](#3-the-bootstrap-was-too-old)). After that, a user with the permissions in [fix 4](#4-strands-lab-didnt-have-permission-to-deploy) is enough.
- Optional: [aws-vault](https://github.com/ByteNess/aws-vault). The commands below use it.

If you have the old Python-based AgentCore starter toolkit installed, uninstall it. It also provides an `agentcore` command, which clashes with the new CLI.

---

### How to run it

The commands use [aws-vault](https://github.com/ByteNess/aws-vault) with a profile called `strands-lab`.

**Not using aws-vault?** Drop the `aws-vault exec strands-lab --` prefix and point the AWS SDK at your own profile instead. Both boto3 and the `agentcore` CLI read these:

```bash
export AWS_PROFILE=<your-profile>    # or sign in first with: aws login
export AWS_REGION=us-east-1           # read by the agentcore CLI
export AWS_DEFAULT_REGION=us-east-1   # read by boto3
```

Set both region variables. Python's boto3 reads `AWS_DEFAULT_REGION`, and an `AWS_REGION` alone won't override a different region in your profile. If Strands finds no region at all, it falls back to `us-west-2`, and everything in this lab lives in `us-east-1`.

**Parts A and C**

Create a virtual environment first, so these pinned versions don't clash with anything else you have installed:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
aws-vault exec strands-lab -- python strandsagent.py
aws-vault exec strands-lab -- python squad_demo.py
```

`squad_demo.py` runs in your terminal and waits for you to type a message. Each reply shows a `[ROUTING]` line with the agent that answered. Try a math question, which should go to the Strands agent, then a general question, which should go to the generic LLM. Type `quit` to exit.

Here's what my run looked like (trimmed, see the note below):

```
You: What is 3111696 / 74088?

Tool #1: calculator
The result of 3111696 divided by 74088 is 42. Cluck!

[ROUTING]
  Chosen agent: Calculator/Time/Keyword Chicken Agent

Assistant: The result of 3111696 divided by 74088 is 42. Cluck!

You: What is the capital of France?

[ROUTING]
  Chosen agent: General Bedrock Assistant

Assistant: The capital of France is Paris. ...
```

I removed the `INFO` log lines, Nova Lite's `<thinking>` text and most of the Paris answer from the output. The "42" answer shows up twice because the Strands agent prints it while it works, then Agent Squad prints it again after `Assistant:`.

#### Part B

Run these from `BedrockAgentCoreApp/`.

1. **Install the AgentCore CLI.** It's an npm package that deploys with CDK. I used Node 22 and CLI version 1.0.3.

   ```bash
   npm install -g @aws/agentcore
   ```

2. **Check your account is ready.** The CLI needs CDK bootstrap version 30 or newer in `us-east-1`. Run this command to get your current version, or you might get an error if you've never bootstrapped:

   ```bash
   aws ssm get-parameter --name /cdk-bootstrap/hnb659fds/version --region us-east-1 --query Parameter.Value
   ```

   If it's missing, below 30 or stuck, see [fix 2](#2-the-deploy-failed-on-the-cdk-bootstrap-stack) and [fix 3](#3-the-bootstrap-was-too-old). If you deploy as a user without admin rights, see [fix 4](#4-strands-lab-didnt-have-permission-to-deploy) for the permissions.

3. **Add your account ID.** Copy the example file, then put your account ID in it:

   ```bash
   cp agentcore/aws-targets.example.json agentcore/aws-targets.json
   ```

4. **Deploy.** It takes a few minutes. When it works, it ends with `deployed project 'BedrockAgentCoreApp' to target 'default'`.

   ```bash
   aws-vault exec strands-lab -- agentcore deploy
   ```

5. **Say hello.** The session ID has to be at least 33 characters, which a UUID plus a suffix covers. The `actorId` is who's talking, and memory uses it (see [Memory](#memory) below).

   ```bash
   aws-vault exec strands-lab -- agentcore invoke --runtime agent \
     --session-id "$(uuidgen)-test1" \
     --payload '{"prompt": "Hi! My name is Chigi and my favourite food is jollof rice.", "actorId": "chigi"}'
   ```

   Mine replied (trimmed):

   ```
   {"response": "Hi Chigo! Jollof rice is a popular dish in many West African countries ... Cluck!"}
   ```

**The AgentCore entrypoint, locally (optional)**

```bash
aws-vault exec strands-lab -- python agentcore.py
```

Then, in a second terminal:

```bash
curl -s -X POST localhost:8080/invocations -H "Content-Type: application/json" \
  -d '{"prompt": "What time is it, and what is 3111696 / 74088?"}'
```

**When you're done**, delete the `AgentCore-BedrockAgentCoreApp-default` stack in CloudFormation. The runtime and memory are billed resources.

---

### What I had to fix

These are in the order I ran into them. Each one has the error I saw and what fixed it.

#### 1. The calculator and clock tools stopped importing

Frank's code imports `calculator` and `current_time` from `strands_tools`. Strands deprecated that package in favour of [vended tools](https://strandsagents.com/docs/user-guide/migrate/strands-agents-tools/) in the core SDK, and version 0.9.0 (released November 4, 2026) removed both tools. Importing them now raises:

```
ImportError: calculator was removed in v0.9.0. To achieve similar functionality, use the shell tool vended by strands-agents ...
```

Part B's `pyproject.toml` doesn't pin the package, so it pulled 0.9.0 and hit this first. For part B, I wrote a small calculator of my own in `app/agent/tools/calculator.py`. It only allows arithmetic. The deployed agent doesn't have the clock. Strands' migration guide replaces it with a context plugin rather than a tool. For parts A and C, `requirements.txt` pins `strands-agents-tools==0.8.5`, which still works with a deprecation warning.

#### 2. The deploy failed on the CDK bootstrap stack

The new CLI deploys with CDK, and CDK needs a `CDKToolkit` stack in your account. Mine was stuck in `UPDATE_ROLLBACK_FAILED`, so every deploy failed. I continued the rollback (CloudFormation's `ContinueUpdateRollback`, also under **Stack actions** in the console), and the stack went back to `UPDATE_ROLLBACK_COMPLETE`.

#### 3. The bootstrap was too old

With the stack unstuck, it was still on bootstrap version 28. The AgentCore CLI needs version 30 or newer. I ran `cdk bootstrap aws://<account-id>/us-east-1` with an admin profile, which brought it to version 32.

I ran it myself on purpose. If you let `agentcore deploy` bootstrap for you, it creates a customer managed KMS key, which costs about $1 a month.

#### 4. `strands-lab` didn't have permission to deploy

I didn't want to deploy as my admin user, so I gave `strands-lab` an inline policy with just what the deploy uses. It's in [`iam/agentcore-deploy.json`](iam/agentcore-deploy.json), with placeholders for your account ID:

- `sts:AssumeRole` on the 2 CDK roles, `cdk-hnb659fds-deploy-role-<account-id>-us-east-1` and `cdk-hnb659fds-file-publishing-role-<account-id>-us-east-1`
- `cloudformation:DescribeStacks` on `CDKToolkit` and `AgentCore-BedrockAgentCoreApp-default`

One thing to know: with the default bootstrap, CloudFormation runs your deploy as a role with `AdministratorAccess`. So being able to assume the deploy role is close to admin anyway.

#### 5. `agentcore` wasn't found

```
aws-vault: error: exec: exec: "agentcore": executable file not found in $PATH
```

I installed the CLI under a Node version managed by [nvm](https://github.com/nvm-sh/nvm), and my shell wasn't loading nvm. Running `source ~/.nvm/nvm.sh && nvm use 22` first fixed it.

#### 6. Invoke was denied, twice

The deploy worked, but `agentcore invoke` was denied on `bedrock-agentcore:GetAgentRuntime`. After I added that, it was denied on `InvokeAgentRuntimeForUser`. The CLI sends a user ID header, so it needs that action as well as `InvokeAgentRuntime`. The second inline policy, [`iam/agentcore-invoke.json`](iam/agentcore-invoke.json), allows all 3 on the runtime's ARN. The runtime ID is in the AgentCore console under **Runtimes**.

#### 7. Invoke with flags needs `--runtime`

```
Error: specify exactly one of --runtime, --harness, --gateway
```

Plain `agentcore invoke` worked without it. Once I passed flags like `--session-id`, I had to name the runtime with `--runtime agent`.

#### 8. Reading memory was denied

```
Error: User: arn:aws:iam::<account-id>:user/strands-lab is not authorized to perform this operation
```

This came from `agentcore memory record list`. The message doesn't name the action, but the command calls `ListMemoryRecords`. A third inline policy, [`iam/agentcore-memory-read.json`](iam/agentcore-memory-read.json), allows `ListMemoryRecords` and `GetMemoryRecord` on the memory's ARN.

#### 9. The memory came back empty

The list returned `"memoryRecordSummaries": []` even though the conversation was saved. There were 2 reasons:

- **The namespace needs the full path.** `--namespace /users/chigi` returned nothing, even though the CLI help calls it a prefix. `/users/chigi/facts` worked.
- **Extraction is slow.** It took about 16 minutes for my facts to show up.

#### 10. Agent Squad wasn't installed

`requirements.txt` didn't include `agent-squad`, so `squad_demo.py` failed with `ModuleNotFoundError: No module named 'agent_squad'`. I added `agent-squad[aws]==1.1.4` to it. The `aws` extra is the one with the Bedrock classifier.

#### 11. A stale Bedrock API key overrode my credentials

```
AccessDeniedException ... Authentication failed: Please make sure your API Key is valid.
```

If `AWS_BEARER_TOKEN_BEDROCK` is set, boto3 sends that Bedrock API key instead of your IAM credentials. I had set one with `launchctl setenv`, so every app on my Mac had it, and it had expired. `unset AWS_BEARER_TOKEN_BEDROCK` fixed it for the terminal, and `launchctl unsetenv AWS_BEARER_TOKEN_BEDROCK` removes it everywhere.

#### 12. `agentcore.py` imported a tool that didn't exist yet

```
ImportError: cannot import name 'shell' from 'strands.vended_tools'
```

`shell` arrived in `strands-agents` 1.51.0, and `requirements.txt` pins 1.50.1. I could have upgraded, but `shell` lets the agent run any command on the machine it's running on, which is a lot of power for a lab other people will copy. So `agentcore.py` now uses the same `calculator` and `current_time` tools as part A.

---

### Memory

I added [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html) to part B. It isn't in the video. `agentcore.json` declares a semantic strategy, which keeps facts per user in `/users/{actorId}/facts`, and an episodic one. `main.py` passes the session manager from `memory/session.py` to the agent, so it loads that user's facts before it answers and saves the conversation after.

The agent trusts whatever `actorId` the caller sends. Anyone who can invoke the runtime could send `"actorId": "chigi"` and get my facts back. That's fine for a lab only you can call. For real users, take the user ID from an authenticated identity instead.

To test it:

1. Tell the agent a fact, with an `actorId` (step 5 of [Part B](#part-b)).
2. Wait for the fact to be extracted (see [fix 9](#9-the-memory-came-back-empty)):

   ```bash
   aws-vault exec strands-lab -- agentcore memory record list \
     --id <memory-id> --namespace /users/chigi/facts
   ```

   Find `<memory-id>` in the Amazon Bedrock AgentCore console under **Memory**. Its name starts with `BedrockAgentCoreApp_default_agentMemory-`.

3. Ask "What is my name and what food do I like?" in a new session with the same `actorId`. It should know.
4. Ask the same thing with a different `actorId`. It shouldn't.

Mine answered "Chigi, you love jollof rice!" in step 3, and asked who I was in step 4.

Nova Lite also prints its `<thinking>` in the reply. I left it in.
