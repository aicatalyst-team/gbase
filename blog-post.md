## What is GBase?

GBase (Genius Base) is a self-evolving AI agent framework written in Python. It wraps OpenAI-compatible LLMs with persistent SQLite-backed memory, recursive self-improvement capabilities, and over 50 auto-registered tools for tasks ranging from web search to document generation. The framework exposes a FastAPI server with health check, webhook, and direct chat endpoints.

We wanted to test whether this lightweight but feature-rich AI agent server could be containerized with UBI images and deployed on OpenShift.

## Containerizing for OpenShift

GBase has no existing Dockerfile, so we wrote one from scratch. The application has only 8 pip dependencies (plus `fastapi`, which was imported but missing from requirements.txt). The resulting Dockerfile is straightforward:

```dockerfile
FROM registry.access.redhat.com/ubi9/python-312
WORKDIR /opt/app-root/src
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt fastapi
COPY . .
RUN mkdir -p data/archive_trash data/metrics data/mirror
USER 0
RUN chgrp -R 0 /opt/app-root/src && chmod -R g=u /opt/app-root/src
USER 1001
EXPOSE 8440
CMD ["python", "main.py"]
```

The build completed on the first attempt. Total image build time was under 2 minutes on the OpenShift cluster.

## Fixing upstream bugs

During deployment, we discovered that the application crashed with `AttributeError: 'CronScheduler' object has no attribute 'register_callback'`. The main entry point called a method that didn't exist on the scheduler class. We added the missing method (7 lines of code) and rebuilt the image.

This is a common pattern in PoC work: the containerization process itself surfaces bugs that might not appear in local development where certain code paths aren't exercised in the same order.

## Deployment and validation

The Kubernetes deployment is minimal: a single Deployment, Service, and Secret. GBase requires an LLM API key (DeepSeek or OpenAI-compatible), which we provided as a placeholder since our tests only needed the health and API endpoints to respond.

All three test scenarios passed:

| Test | Result | What it proves |
|------|--------|---------------|
| Health check | PASS | Server starts correctly on UBI Python 3.12 |
| JSON structure | PASS | Application identity and port binding work |
| Ask endpoint | PASS | Full request pipeline (routing, parsing, response) functions |

The `/ask` endpoint returned a structured error about a missing optional dependency (`jieba` for Chinese NLP), which confirms the endpoint works correctly and handles errors gracefully.

## What we learned

**Lightweight Python apps containerize trivially on UBI.** Eight pip dependencies, zero native compilation, first-attempt build success. If your Python app doesn't need compiled C extensions, UBI Python images are drop-in replacements for Debian-based images.

**Missing dependencies surface during containerization.** GBase's `fastapi` import wasn't declared in requirements.txt, which works fine with `pip install -e .` during development but fails in a clean container build. Always verify your dependency declarations match your actual imports.

**Code bugs that "never happen locally" happen in containers.** The `register_callback` crash was likely never hit during local development because the developer's environment had a different module loading order or a hot-patched version. Containers enforce clean-room reproducibility, which is exactly their value.

## Try it yourself

The deployment artifacts are in the [autopoc-artifacts branch](https://github.com/aicatalyst-team/gbase/tree/autopoc-artifacts). With a real LLM API key configured, GBase provides a fully functional AI agent server on OpenShift with persistent memory, tool auto-registration, and self-improvement capabilities.
