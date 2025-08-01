# -NHS-Wait-Predictor1-
"AI tool predicting Glasgow hospital wait times"
# GLASGOW HOSPITAL WAIT TIME PREDICTOR
import streamlit as st
import pandas as pd
from sklearn.linear_model import LinearRegression

st.title("🏥 NHS Scotland A&E Wait Time Predictor")
st.write("Self-taught AI project for Glasgow healthcare")

# Sample data
data = {'month': [1,2,3,4,5,6,7,8,9,10,11,12],
        'wait_hours': [3.2,3.5,2.8,2.6,2.9,3.8,4.1,3.9,3.2,3.0,3.3,4.0]}
df = pd.DataFrame(data)

# User inputs
month = st.slider("Select month", 1, 12, 6)
is_holiday = st.checkbox("Public holiday?")

# AI model
model = LinearRegression()
model.fit(df[['month']], df['wait_hours'])
prediction = model.predict([[month]])[0] * (1.3 if is_holiday else 1.0)

st.success(f"Predicted wait: {prediction:.1f} hours")
st.caption("Created by Ahmad Abousalem | Glasgow")
