# LLM Tool/Function Calling

*Function calling is the ability to reliably connect LLMs to external tools to enable effective tool usage and interaction with external APIs.*

This is often a fine-tuned feature, not available to all models, but super useful where it is!

### Common use cases

Function calling allows you to more reliably get structured data back from the model. For example, you can:

* Create assistants that answer questions by calling external APIs
     * e.g. define functions like `send_email(to: string, body: string)`, or `get_current_weather(location: string, unit: 'celsius' | 'fahrenheit')`
* Convert natural language into API calls
     * e.g. convert "Who are my top customers?" to `get_customers(min_revenue: int, created_before: string, limit: int)` and call your internal API
* Extract structured data from text
     * e.g. define a function called `extract_data(name: string, birthday: string)`, or `sql_query(query: string)`
 
### The basic sequence of steps for function calling is as follows:

1. Call the model with the user query and a set of functions defined in the functions parameter.
2. The model can choose to call one or more functions; if so, the content will be a stringified JSON object adhering to your custom schema
3. Parse the string into JSON in your code, and call your function with the provided arguments if they exist.
4. Call the model again by appending the function response as a new message, and let the model summarize the results back to the user.

While the name implies that the model is performing some action, this is actually not the case! The model is coming up with the arguments to a tool, and actually running the tool (or not) is up to the user
