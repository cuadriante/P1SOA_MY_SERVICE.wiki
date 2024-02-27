## Required Inputs

To utilize the API correctly, users should utilize the "Get Recommendation" request, which requires three inputs: "input," "recommendation_of," and "recommendation_type."

* Input 

The "input" parameter represents one or more components of the dish, such as the main dish, dessert, or drink, for which the user desires recommendations. 

* Recommendation_Of

The "recommendation_of" parameter specifies what the user wants to be recommended based on the remaining components of the dish. This should be the other remaining component(s) that were not included in the "input" parameter. For instance, if the user specifies the main dish in the "input," then "recommendation_of" could be set to either dessert or drink. 

* Recommendation_type 

Lastly, the "recommendation_type" parameter determines the type of recommendation the user prefers. It can be set to "default" for predefined recommendations, "ai" to utilize AI-based recommendations, or "external" to obtain recommendations from an external endpoint. By providing these inputs correctly, users can tailor their requests and receive relevant recommendations based on their preferences.

## Output

The recommendation message is generated in response to the input provided by the user and the desired recommendation target. For example, if the user requests a recommendation for the dessert component based on the main dish they have selected, the output message will specify the recommended dessert option. Similarly, if the user opts for recommendations based on an AI model or an external endpoint, the output message will reflect the recommended item sourced from these sources accordingly.