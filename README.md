<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/e4443ec5-bf36-42c1-b720-e1afd0533af9" />

# Powering Up Kubernetes Cluster With AI

## 📌What K8sGPT actually does:

✅ Analyzes your K8s cluster.

✅ Diagnoses issues in plain English (Finally something I really wanted as a beginner🙏). 

✅ Tells you why your pod hates to run — and how to fix it 

✅ Doesn’t need you to be an SRE GOD to understand cluster chaos

## Lets try K8sGPT and End This copy logs > paste to ChatGPT > cry phase 😼🚀

## 🛠️ Step-by-Step: Installing k8sgpt using Helm:

1️⃣ Add the Helm repo & Update :

```
helm repo add k8sgpt https://charts.k8sgpt.ai/
helm repo update
```

2️⃣ Install the k8sgpt operator :

```
helm install release k8sgpt/k8sgpt-operator -n k8sgpt-operator-system --create-namespace
```

3️⃣ Installing k8sgpt via .deb package :

```
curl -LO https://github.com/k8sgpt-ai/k8sgpt/releases/download/v0.4.1/k8sgpt_amd64.deb
sudo dpkg -i k8sgpt_amd64.deb
```

4️⃣ Installing Google Cloud SDK (CLI) :

Downloads the Google Cloud SDK tarball (google-cloud-cli-linux-x86_64.tar.gz) for Linux from the official Google servers.

```
curl -O https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-linux-x86_64.tar.gz 

# Extract it
tar -xf google-cloud-cli-linux-x86_64.tar.gz

# Running the installation script
./google-cloud-sdk/install.sh
```

And yup.. We are done with installing our saviour..

## 🤖 Lets do some AI Stuff (Coz its trending🫡) :

Generate an API key from [AI STUDIO](https://aistudio.google.com/)

paste this command on your K8s cluster (with your key)👇

```
k8sgpt auth add --backend google --model "gemini-2.0-flash" --password "key"

k8sgpt auth list
```


<img width="508" height="462" alt="image" src="https://github.com/user-attachments/assets/6484a9f5-93c7-4a06-9c8f-8d9eb6161f7a" />


if this works...

we’re done! K8sGPT is all set — You nailed it, Buddy!!🎉

## Let me break a pod real quick and see what K8sGPT has to say about it 😈

Let’s mess things up on purpose — Can you spot the error in this one? 👀


<img width="923" height="174" alt="image" src="https://github.com/user-attachments/assets/dea9b3f5-43cc-4b8c-bc80-10835dc40099" />


Haha, gotcha! It’s htpd, not httpd. One letter, whole headache.

No surprise, our old friend ImagePullBackOff showed up instantly 😂


<img width="854" height="120" alt="image" src="https://github.com/user-attachments/assets/1845c61f-0d3d-4ac1-890a-4887134853aa" />



Let’s put K8sGPT to the test… I messed up something. Can it find the culprit? 🔍

Simply, Hit this command:

```
k8sgpt analyze --explain --backend google
```

## 🔍 k8sGPT analyze:

Starts the analysis of your Kubernetes cluster — it scans for issues like:

- Failing pods
- Crash loops
- Misconfigured services
- Unavailable endpoints
- Image pull errors (ImagePullBackOff, etc.)

<img width="1897" height="582" alt="image" src="https://github.com/user-attachments/assets/735ae566-0f9d-4286-abe9-579c6e9d75b1" />


Turns out it was all about the image name. K8sGPT nailed it with the most logical advice: “Just double-check it.”


<img width="987" height="150" alt="image" src="https://github.com/user-attachments/assets/19ca756a-73e1-4263-ad04-ad2b9bc8d151" />


## So there you have it, folks!

No more error logs, no more random guesses, and no more blindly copying-pasting into ChatGPT. 

K8sGPT is here to save the day — no matter what chaos your cluster throws at you.

Whether you're a newbie DevOps engineer or your teams saviour, K8sGPT makes debugging feel like a piece of cake. (I like the chocolate one though) 😋

So go ahead, break a pod on purpose, and let K8sGPT do the debugging and comment down some real life example where you find this useful?.🧑💻💪

Happy K8sing, and may the pods stay healthy! 🚀🎉


