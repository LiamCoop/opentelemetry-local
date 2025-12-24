FROM grafana/grafana:10.4.2

ENV GF_AUTH_ANONYMOUS_ENABLED=true \
    GF_AUTH_ANONYMOUS_ORG_ROLE=Admin \
    GF_AUTH_DISABLE_LOGIN_FORM=true

COPY datasources.yaml /etc/grafana/provisioning/datasources/datasources.yaml

EXPOSE 3000
