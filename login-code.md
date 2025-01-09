```javascript
import React, { useState } from 'react';
import axios from 'axios';

const Login = () => {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [response, setResponse] = useState(null);
  const [error, setError] = useState(null);

  const handleLogin = async () => {
    try {
      const options = {
        method: 'get',
        url: 'http://bidwheels-api-env.eba-ts5rcstj.us-east-1.elasticbeanstalk.com/login',
        params: { username, password },
        headers: {
          'Cache-Control': 'no-cache',
          Accept: '*/*',
          'User-Agent': 'Fetch Client',
          'Accept-Encoding': 'gzip, deflate',
          Connection: 'keep-alive'
        }
      };

      const response = await axios.request(options);
      setResponse(response.data);
    } catch (error) {
      setError(error);
    }
  };

  return (
    <div>
      <h1>Login</h1>
      <input
        type="text"
        placeholder="Username"
        value={username}
        onChange={(e) => setUsername(e.target.value)}
      />
      <input
        type="password"
        placeholder="Password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />
      <button onClick={handleLogin}>Login</button>
      {response && <div>Response: {JSON.stringify(response)}</div>}
      {error && <div>Error: {error.message}</div>}
    </div>
  );
};

export default Login;
```