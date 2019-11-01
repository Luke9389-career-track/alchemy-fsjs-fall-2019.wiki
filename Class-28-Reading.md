A functional component is just a plain JavaScript function which accepts props as an argument and returns a React element.

Because a functional component is just a plain JavaScript function, you cannot use setState() in your component.

You should use functional components if you are writing a presentational component which doesn’t have its own state or needs to access a lifecycle hook.