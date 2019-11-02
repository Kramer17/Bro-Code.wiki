https://reactjs.org/


Setting variables 
```
const AutocompleteCircuit = (props) => {
  const { classes, theme, station } = props
  const [{ fieldConfig, selectedStations, requestInfo, selectedDispatchCenter }, dispatch] = useStateValue()
  const [mappedCircuits, setMappedCircuits] = useState([])

}
```
