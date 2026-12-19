
Python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/")
def home():
    return """
    <h1>SI CORE 0.1</h1>
    <h2>Global Economic Intelligence</h2>
    <p>System Online</p>
    <p>Opportunity Engine Ready</p>
    """

@app.route("/status")
def status():
    return jsonify({
        "system": "SI CORE",
        "version": "0.1",
        "status": "online",
        "mission": "Discover economic opportunities"
    })

if __name__ == "__main__":
    app.run(debug=True)
