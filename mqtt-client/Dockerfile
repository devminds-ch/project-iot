FROM python:slim@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d
RUN pip install paho-mqtt
COPY sensor.py /sensor.py
ENTRYPOINT ["python", "/sensor.py"]