# Creating Analyzers
Analyzers are the eyes of your laboratory. They take raw data such as images from a camera or logs from a sensor and process them to determine the result of an experiment step.

## The Core Concept
An Analyzer sits in the loop to answer the question: "_Did this step work, and what was the result?_"
* **Input:** A dictionary of data points (defined by you).
* **Output:** An `Analysis` object containing the result value and a status flag indicating if the calculation completed successfully.

**Important:** The Analyzer does not decide if the experiment passed or failed. It only reports the data. ARES is responsible for checking that data against your experiment's Stop Conditions (if applicable).

## Key Classes
`AresAnalyzerService`
* `add_analysis_parameter(name, type)`: Tells ARES what data this analyzer expects to receive. For example, if you are analyzing a print, you might request parameters like `"LayerHeight"` or `"CameraImage"`

`AnalysisRequest`
* `request.inputs`: A dictionary containing the data sent from ARES.

`Analysis(result, outcome)`: The object you must return from your custom analysis logic.
* `result`: The calculated metric (e.g., `95.5`).
* `outcome`: An `Outcome` Enum indicating if the code ran successfully (e.g., `SUCCESS` or `FAILURE`).

## Example Implementation
```Python
from PyAres import AresAnalyzerService, AnalysisRequest, Analysis, AresDataType, Outcome

def analyze_sample(request: AnalysisRequest) -> Analysis:
    # 1. Extract inputs
    # 'Growth_Metric' would come from a sensor or previous step
    raw_value = request.inputs.get("Growth_Metric")

    if raw_value is None:
        return Analysis(result=0.0, Outcome = Outcome.FAILURE)
    
    # 2. Perform Logic
    print(f"Analyzing sample with value: {raw_value}")
    
    calculated_score = raw_value * 1.5 # Placeholder logic
    is_success = calculated_score > 10.0 # Define success criteria
    
    # 3. Return Result
    return Analysis(result=calculated_score, outcome=Outcome.SUCCESS)

if __name__ == "__main__":
    service = AresAnalyzerService(
        analyze_sample, 
        "Growth Analyzer", 
        "0.1.0", 
        "Calculates growth viability"
    )

    # Define what data we need from ARES
    service.add_analysis_parameter("Growth_Metric", AresDataType.NUMBER)

    service.start()
```