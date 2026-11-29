FROM python:3.10-slim

WORKDIR /app

# Install dependencies
COPY application/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Create a non-root user
RUN useradd --create-home taskflowuser

COPY application/app ./app

# Set ownership
RUN chown -R taskflowuser:taskflowuser /app

# Switch to non-root user
USER taskflowuser

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]