FROM quay.io/keycloak/keycloak:26.1.1

COPY providers/keycloak-theme.jar /opt/keycloak/providers/

RUN /opt/keycloak/bin/kc.sh build
