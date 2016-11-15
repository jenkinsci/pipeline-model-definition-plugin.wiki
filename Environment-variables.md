Environment variables are set using name/value pairs:


```
pipeline {
    environment {
        FOO = "BAR"
    }

    agent label:"master"

    stages {
        stage("foo") {
            steps {
                sh 'echo "FOO is $FOO"'
            }
        }
    }
}
```

You can add many more variables, one per line, like so: 

```
    environment {
        FOO = "BAR"
        BAZ = "bang"
    }

```

Environment variables can be set globally (like the above) or per stage. If they are set per stage, they only apply to the running stage. Other stages will not get those environment variables. 