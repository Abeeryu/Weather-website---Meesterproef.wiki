## Progressive Enhancement Approach

The application follows the principles of progressive enhancement by separating structure, presentation, and behavior. Semantic HTML provides the foundation, CSS improves the visual design, and JavaScript enhances the user experience through dynamic data fetching and interface updates.

### HTML (Structure Layer)

The interface is built using semantic HTML elements such as:

- <form> for user input
- <label> for accessibility
- <input> for entering a city name
- <button> for submitting the search

### CSS (Presentation Layer)

CSS is used to improve the appearance and usability of the application. It doesn't change the functionality of the application.

### JavaScript (Enhancement Layer)

JavaScript enhances the user experience by:

- Handling form submission without reloading the page
- Fetching weather data from the OpenWeather API
- Updating the interface dynamically
- Displaying loading and error states

Example


```
function handleSubmit(event) {
event.preventDefault();
getWeather(city); }
```


