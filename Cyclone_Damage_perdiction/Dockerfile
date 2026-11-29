FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# GitHub's raw endpoint contains only the Git LFS pointer; fetch the actual model.
ADD https://media.githubusercontent.com/media/prithul7/DisasterIQ/main/Cyclone_Damage_perdiction/damage_model_balanced.h5 /app/damage_model_balanced.h5

CMD ["/bin/sh", "-c", "streamlit run Disaster-OS.py --server.address 0.0.0.0 --server.port ${PORT:-8501} --server.headless true"]
