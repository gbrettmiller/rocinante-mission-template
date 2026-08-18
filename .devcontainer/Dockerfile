FROM mcr.microsoft.com/devcontainers/javascript-node:1-22-bookworm

# corepack needs to write into /usr/local/bin, which the non-root "node"
# user can't do at container-start time — do it once at build time as
# root instead of granting the user standing sudo for it.
RUN corepack enable

# Drop the base image's passwordless sudo grant for "node" — this
# container doesn't need it after the corepack setup above.
RUN rm -f /etc/sudoers.d/node

USER node
