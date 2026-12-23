# syntax=docker/dockerfile:1
# Test image for container-image's build secrets: the build fails unless both BuildKit secrets arrive, the NuGet
# config credits the source named by nuget-source, and neither secret ends up in a layer.
FROM alpine:3.21
RUN --mount=type=secret,id=nugetconfig,target=/root/.nuget/NuGet/NuGet.Config \
    --mount=type=secret,id=npmtoken,env=NODE_AUTH_TOKEN \
    grep -q '<sample-feed>' /root/.nuget/NuGet/NuGet.Config \
    && grep -q 'key="ClearTextPassword" value=".\+"' /root/.nuget/NuGet/NuGet.Config \
    && [ -n "$NODE_AUTH_TOKEN" ] \
    && echo "build secrets arrived" > /ok
RUN [ ! -e /root/.nuget/NuGet/NuGet.Config ] && [ -z "${NODE_AUTH_TOKEN:-}" ]
# A test image still runs as a non-root user (Trivy DS-0002).
USER 65534:65534
