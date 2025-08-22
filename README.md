# LLama Stack UI OpenShift

## Build image

```bash
podman build --platform linux/amd64 -f Containerfile -t quay.io/jonkey/streamlit_client:0.1 .
```
## Local run
```bash
python3.12 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt

export LLAMA_STACK_ENDPOINT=<llama stack server endpoint>

streamlit run app.py
```
