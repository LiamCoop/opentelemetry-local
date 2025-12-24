FROM otel/opentelemetry-collector-contrib:0.95.0

COPY otel-collector-config.yaml /etc/otel/config.yaml

EXPOSE 4317 4318 8888 8889 13133

CMD ["--config=/etc/otel/config.yaml"]
