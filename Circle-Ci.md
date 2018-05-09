version: 2
jobs:
  build:
    working_directory: /app
    docker:
      - image: docker:17.05.0-ce-git
    steps:
      - checkout
      - setup_remote_docker
      - run:
          name: Install AWS Dependencies
          command: |
            apk add --no-cache \
              py-pip=9.0.0-r1
            pip install \
              docker-compose==1.12.0 \
              awscli==1.11.76
      - run:
          name: AWS login
          command: |
            if [ "${CIRCLE_BRANCH}" == "master" ]; then
              login="$(aws ecr get-login --region us-west-1)"
              ${login}
            fi
  
      - run:
          name: Build application Docker image
          command: |
            docker build -t 573936959289.dkr.ecr.us-west-1.amazonaws.com/stateofca/dmv-vtr-service:latest -t 573936959289.dkr.ecr.us-west-1.amazonaws.com/stateofca/dmv-vtr-service:commit-${CIRCLE_SHA1} .
      - deploy:
          name: Push application Docker image
          command: |
            if [ "${CIRCLE_BRANCH}" == "master" ]; then
              login="$(aws ecr get-login --region us-west-1)"
              ${login}  
              docker push 573936959289.dkr.ecr.us-west-1.amazonaws.com/stateofca/dmv-vtr-service:latest
              docker push 573936959289.dkr.ecr.us-west-1.amazonaws.com/stateofca/dmv-vtr-service:commit-${CIRCLE_SHA1}
            fi