FROM node:22-alpine
EXPOSE 8080
EXPOSE 8888

WORKDIR /app

# Configure default user environment, re-use node user/group
#RUN chown -R node /app
#USER node
#RUN id node
ARG USER_ID=${USER_UID:-1000}
ARG GROUP_ID=${USER_GID:-1000}
RUN apk add --no-cache shadow && \
    usermod -u ${USER_ID} -l user node && \
    groupmod -g ${GROUP_ID} -n user node && \
    chown -R user:user /home/node

USER user

# RUN yarn

# CMD yarn run dev
