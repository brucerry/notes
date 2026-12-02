FROM ghcr.io/home-assistant/home-assistant:2026.11.3

COPY configuration.yaml my-project-modbus.yaml my-project-dashboard.yaml secrets.yaml /config/
RUN sed -i 's/"SET_DUT_IPV4"/!env_var MY_PROJECT_DUT_HOST/' /config/secrets.yaml

EXPOSE 8123
ENTRYPOINT ["python", "-m", "homeassistant"]
CMD ["--config", "/config"]
