---
name: container-images
description: Build smaller or safer Docker images with multi-stage builds, slim bases, .dockerignore, cached layers, and no secrets in layers or history.
---

1. Measure first: `docker images`, `docker history --no-trunc <img>`, `docker image inspect`. Find the big layers and anything copied in by accident (`.git`, venvs, caches, tests, data, keys).
2. Keep behaviour identical: same entrypoint/cmd, workdir, user, exposed ports, env, and runtime files. Run the image and the task's own check after every change.
3. Make it smaller: use a multi-stage build where compilers and build deps stay in the builder stage; use a slim or distroless runtime base on the same libc (Debian builder → `-slim` runtime, not alpine for glibc wheels); `pip install --no-cache-dir`; `apt-get install --no-install-recommends` and `rm -rf /var/lib/apt/lists/*` in the same RUN; copy only what runs; add a `.dockerignore`.
4. Deleting a file in a later layer does not shrink the image or hide its contents. Remove it in the same RUN, or don't copy it in at all.
5. Secrets never go into `COPY`, `ARG`, `ENV`, or a RUN that writes them to disk. Use `RUN --mount=type=secret,id=...` for build time and env/volumes at runtime. Check with `docker history` and by searching the layers (`docker save img | tar -x`) that the secret is gone.
6. Order layers from least to most frequently changed (deps before source) so rebuilds stay fast. Builds are slow: change several Dockerfile lines per rebuild, not one.
