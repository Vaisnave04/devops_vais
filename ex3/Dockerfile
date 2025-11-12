# Use a slim Python base image
FROM python:3.9-slim

# Improve logging & disable bytecode files
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Copy requirements and install first for caching
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy app code
COPY . .

# Expose the port Flask listens on
EXPOSE 5000

# Run the app
CMD ["python", "app.py"]