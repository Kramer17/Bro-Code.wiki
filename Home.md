https://reactjs.org/
~This is how you set the state of variables initially ~
const AutocompleteCircuit = (props) => {
  const { classes, theme, station } = props
  const [{ fieldConfig, selectedStations, requestInfo, selectedDispatchCenter }, dispatch] = useStateValue()
  const [mappedCircuits, setMappedCircuits] = useState([])

}

