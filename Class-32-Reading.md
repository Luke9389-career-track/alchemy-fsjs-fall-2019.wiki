https://reactjs.org/docs/hooks-effect.html

Q: What does useEffect do? 
A: Tells React that your component needs to do something after render. 

Q: Why is useEffect called inside a component? 
A: Placing useEffect inside the component lets us access the count state variable (or any props) right from the effect.

Q: Does useEffect run after every render? 
A: Yes! By default, it runs both after the first render and after every update. 