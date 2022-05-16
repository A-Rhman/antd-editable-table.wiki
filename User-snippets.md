`
{
  // Place your snippets for typescriptreact here. Each snippet is defined under a snippet name and has a prefix, body and
  // description. The prefix is what is used to trigger the snippet and the body will be expanded and inserted. Possible variables are:
  // $1, $2 for tab stops, $0 for the final cursor position, and ${1:label}, ${2:another} for placeholders. Placeholders with the
  // same ids are connected.
  // Example:

  "Typescript React Function Component": {
    "prefix": "rh",
    "body": [
      "import {FC} from 'react'",
      "",
      "interface ${TM_FILENAME_BASE/(.*)/${1:/capitalize}/}Props {",
      "$1",
      "}",
      "",
      "const ${TM_FILENAME_BASE/(.*)/${1:/capitalize}/}: FC<${TM_FILENAME_BASE/(.*)/${1:/capitalize}/}Props> = ({$2}) => {",
      "\t\treturn ($3);",
      "}",
      "",
      "export default ${TM_FILENAME_BASE/(.*)/${1:/capitalize}/};"
    ],
    "description": "Typescript React Function Component"
  },
  "Typescript React Function Component without props": {
    "prefix": "rhp",
    "body": [
      "import {FC} from 'react'",
      "",
      "const ${TM_FILENAME_BASE/(.*)/${1:/capitalize}/}: FC = () => {",
      "\t\treturn ($1);",
      "}",
      "",
      "export default ${TM_FILENAME_BASE/(.*)/${1:/capitalize}/};"
    ],
    "description": "Typescript React Function Component"
  },
  "React State Hook Function: useState": {
    "prefix": "us",
    "body": ["const [${1},set${1}] = useState<${2}>(${3})"],
    "description": "React State Hook Function"
  },
  "React State Hook Function: useEffect": {
    "prefix": "ue",
    "body": ["useEffect(()=> {console.log(${1})},[]);"],
    "description": "React State Hook Function: useEffect"
  },
  "console.log": {
    "prefix": "cl",
    "body": ["console.log($1)"],
    "description": "console.log"
  },
  "className={classnames()}": {
    "prefix": "cc",
    "body": ["className={classnames('$1')}"],
    "description": "tailwind react stuff"
  }
}
`