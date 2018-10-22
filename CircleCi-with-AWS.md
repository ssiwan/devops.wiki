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
            docker build -t {Registry}.dkr.ecr.us-west-1.amazonaws.com/stateofca/dmv-vtr-service:latest -t stateofca/dmv-vtr-servce:latest .
      - deploy:
          name: Push application Docker image
          command: |
            if [ "${CIRCLE_BRANCH}" == "master" ]; then
              login="$(aws ecr get-login --region us-west-1)"
              ${login}
              docker push {Registry}.dkr.ecr.us-west-1.amazonaws.com/stateofca/dmv-vtr-service:latest
            fi

{Registry}.dkr.ecr.us-west-1.amazonaws.com/stateofca/dmv-mq-base
