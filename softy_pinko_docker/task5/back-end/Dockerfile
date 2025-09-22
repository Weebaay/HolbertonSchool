# Use img
FROM ubuntu:latest

# Update and install 
RUN apt-get update && apt-get upgrade -y
RUN apt-get install -y python3 python3-pip

# "This environment is externally managed"
RUN rm /usr/lib/python*/EXTERNALLY-MANAGED

# Install Flask from pip3
RUN pip3 install flask

# Install Flask and Flask-CORS
RUN pip3 install flask flask-cors

# Dwork report
WORKDIR /app

# Copy file api.py
COPY ./api.py /app/api.py

# Run serveur Flask
CMD ["python3", "api.py"]