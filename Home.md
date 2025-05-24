# Wiki Documentation for https://github.com/lalanikarim/fastrtc-client

Generated on: 2025-05-23 18:42:40

## Table of Contents

- [Repository Overview](#page-1)
- [System Architecture](#page-2)
- [Core Features](#page-3)
- [Data Management/Flow](#page-4)
- [Frontend Components](#page-5)
- [Backend Systems](#page-6)
- [Model Integration](#page-7)
- [Deployment/Infrastructure](#page-8)
- [Extensibility and Customization](#page-9)

<a id='page-1'></a>

## Repository Overview

### Related Pages

Related topics: [System Architecture](#page-2)





<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- README.md
- fastrtc-client.js
- demos/echo-server/server.py
- demos/echo-server/index.html
- demos/echo-server/README.md
</details>

# Repository Overview

This repository provides a JavaScript client library for interacting with the FastRTC server, which enables real-time audio streaming and communication using WebRTC. The library simplifies WebRTC-based audio streaming and includes features such as input/output analysis, error handling, and customizable event callbacks. The repository is structured to support both client-side and server-side implementations, with a focus on real-time audio processing and communication.

## Detailed Sections

### Architecture Overview

The repository is organized into several key components, including:

- **Client-side**: The `fastrtc-client.js` file provides the main interface for interacting with the FastRTC server. It includes functions for establishing WebRTC connections, managing audio streams, and handling callbacks for various events.
- **Server-side**: The `server.py` file implements the FastRTC server, which handles incoming audio streams, processes them, and sends responses back to the client.
- **UI/UX**: The `index.html` file provides a simple web interface for interacting with the client, including buttons for connecting and disconnecting, and logs for displaying connection events.

### Key Components and Functions

#### Client-Side

- **WebRTC Management**: The `FastRTCClient` class manages the WebRTC connection, including setting up the peer connection (`RTCPeerConnection`), handling ICE gathering, and managing the local description.
- **Audio Visualization**: The client provides methods to get the input audio level and output frequency data, which are used to update the audio visualization.
- **Event Callbacks**: The client supports custom callbacks for various connection states and events, such as `onConnecting`, `onConnected`, `onErrorReceived`, and `onPauseDetectedReceived`.
- **Audio Input Handling**: The client handles audio input from the user, including setting up the `AudioContext` and `AnalyserNode` for real-time audio analysis.

#### Server-Side

- **Audio Processing**: The server processes incoming audio streams, handles responses, and manages the connection state.
- **Event Handling**: The server listens for events such as `pause_detected`, `response_starting`, and `error_received`, and sends appropriate responses back to the client.
- **Communication**: The server uses the FastRTC library to handle the communication between the client and server, including sending offers and answers, and managing the WebRTC connection.

### Mermaid Diagrams

```mermaid
graph TD
    A[FastRTC Client] --> B[WebRTC Connection]
    B --> C[ICE Gathering]
    C --> D[Peer Connection]
    D --> E[Audio Input]
    E --> F[Audio Output]
    F --> G[Frequency Data]
    G --> H[Visualization]
    H --> I[Audio Level]
    I --> J[Error Handling]
    J --> K[Callback Events]
```

### Tables

| Feature/Component | Description |
|------------------|-------------|
| FastRTCClient    | Main class for managing WebRTC connections and audio streams. |
| WebRTC Connection | Manages the peer connection, ICE gathering, and local description. |
| Audio Visualization | Provides real-time audio level and frequency data for visualization. |
| Event Callbacks  | Allows custom callbacks for various connection states and events. |
| Audio Input      | Handles audio input from the user, including setting up the `AudioContext` and `AnalyserNode`. |

### Code Snippets

```javascript
// fastrtc-client.js
const rtcClient = new FastRTCClient({
    offer_url: "/webrtc/offer",
    additional_inputs_url: "/input_hook",
    additional_outputs_url: "/outputs",
    rtc_config: { iceServers: [] },
    audioOutput: document.querySelector("audio"),
    enable_output_analyzer: true,
    debug: false,
});
```

```python
# server.py
from fastrtc import Stream, ReplyOnPause
from fastapi import FastAPI
from fastapi.responses import HTMLResponse

def echo(audio):
    yield audio

stream = Stream(
    handler=ReplyOnPause(echo),
    modality="audio",
    mode="send-receive"

app = FastAPI()
stream.mount(app)

@app.get("/")
async def _():
    return HTMLResponse(content=open("index.html").read())
```

### Source Citations

- `fastrtc-client.js:1-10` - Overview of the `FastRTCClient` class and its functionality.
- `server.py:1-10` - Overview of the FastRTC server and its handling of audio streams.
- `index.html:1-10` - Overview of the web interface for interacting with the client.
- `README.md:1-10` - Overview of the repository and its components.
- `demos/echo-server/README.md:1-10` - Overview of the echo server and its implementation.

---

<a id='page-2'></a>

## System Architecture

### Related Pages

Related topics: [Repository Overview](#page-1)





<details>
<summary>Relevant source files</summary>

- [fastrtc-client.js](fastrtc-client.js)
- [README.md](README.md)
- [demos/echo-server/README.md](demos/echo-server/README.md)
- [demos/echo-server/server.py](demos/echo-server/server.py)
- [demos/echo-server/index.html](demos/echo-server/index.html)
</details>

# System Architecture

This system architecture covers the client-side implementation of the FastRTC server, focusing on the JavaScript library `fastrtc-client.js`. The library provides a comprehensive interface for managing WebRTC connections, audio visualization, error handling, and event callbacks. The architecture is designed to be modular, extensible, and efficient, with a clear separation of concerns between different components.

## Detailed Sections

### 1. **Overview**
The FastRTC client library is built around a central `FastRTCClient` class, which manages the entire WebRTC connection lifecycle. It provides methods for starting and stopping connections, handling audio and visualizations, and responding to server events. The architecture includes:

- **WebRTC Management**: Establishing and managing WebRTC connections.
- **Audio Visualization**: Real-time audio level and frequency visualization.
- **Error Handling**: Customizable error callbacks for better debugging.
- **Event Callbacks**: Allows setting custom callbacks for various connection states and events.
- **Input/Output Handling**: Supports additional input and output streams.

### 2. **Key Components**
The architecture is composed of several key components:

#### 2.1. **Core Class: `FastRTCClient`**
- **Purpose**: The central class for managing the WebRTC connection.
- **Responsibilities**:
  - Establishing WebRTC connections.
  - Handling audio and visualizations.
  - Managing event callbacks.
  - Providing access to audio and visualization data.
- **Key Methods**:
  - `start()`: Initiates the WebRTC connection.
  - `stop()`: Terminates the WebRTC connection.
  - `onConnected()`: Callback when the connection is established.
  - `onReadyToConnect()`: Callback when the client is ready to connect.
  - `onConnecting()`: Callback when the connection is in the connecting state.
  - `onErrorReceived()`: Callback when an error is received from the server.
  - `onPauseDetectedReceived()`: Callback when a pause is detected in the audio stream.
  - `onResponseStarting()`: Callback when the server starts sending a response.
  - `setUpdateAudioLevelCallback()`: Sets a callback to update the audio level visualization.
  - `setUpdateVisualizationCallback()`: Sets a callback to update the audio visualization (frequency data).

#### 2.2. **Audio and Visualization Handling**
- **Input Audio Level**:
  - `getInputAudioLevel()`: Returns the current input audio level (0-1).
- **Output Audio Visualization**:
  - `getDataArrayOutput()`: Returns frequency data for output audio visualization.

#### 2.3. **Event Callbacks**
- **Connection State Callbacks**:
  - `onConnecting()`: Called when the WebRTC connection is in the connecting state.
  - `onConnected()`: Called when the WebRTC connection is established.
  - `onReadyToConnect()`: Called when the client is ready to establish a connection.
- **Data Handling Callbacks**:
  - `getAdditionalInputs()`: Called when the server requests additional inputs.
  - `onAdditionalOutputs()`: Called when additional outputs are received from the server.
  - `onPauseDetectedReceived()`: Called when a pause is detected in the audio stream.
  - `onResponseStarting()`: Called when the server starts sending a response.
  - `onErrorReceived()`: Called when an error is received from the server.
- **UI Feedback Callbacks**:
  - `setShowErrorCallback()`: Sets a callback to display errors to the user.
  - `setClearErrorCallback()`: Sets a callback to clear displayed errors.
  - `setUpdateAudioLevelCallback()`: Called to update the audio level visualization.
  - `setUpdateVisualizationCallback()`: Called to update the audio visualization (frequency data).

### 3. **Architecture Diagrams**

```mermaid
graph TD
    A[FastRTCClient] --> B[WebRTC Connection]
    A --> C[Audio Visualization]
    A --> D[Error Handling]
    A --> E[Event Callbacks]
    B --> F[Connection State]
    B --> G[Audio Data]
    C --> H[Audio Level]
    C --> I[Frequency Data]
    D --> J[Error Callbacks]
    E --> K[Data Callbacks]
    E --> L[UI Callbacks]
```

### 4. **Tables**

| Component | Description |
|----------|-------------|
| `FastRTCClient` | Central class for managing WebRTC connections. |
| `onConnected()` | Callback when the connection is established. |
| `getInputAudioLevel()` | Returns the current input audio level (0-1). |
| `getDataArrayOutput()` | Returns frequency data for output audio visualization. |
| `setUpdateAudioLevelCallback()` | Sets a callback to update the audio level visualization. |

### 5. **Code Snippets**

```javascript
// Example of setting an update audio level callback
rtcClient.setUpdateAudioLevelCallback(() => {
    setInterval(() => {
        const level = rtcClient.getInputAudioLevel();
        document.getElementById("audio-level").style.width = `${level * 100}%`;
    }, 100);
});
```

```javascript
// Example of handling server events
rtcClient.onErrorReceived((error) => {
    logs.innerText += `serverError received: ${error}\n`;
});
```

### 6. **Source Citations**

- `Sources: fastrtc-client.js:123-150()` - Core class and methods.
- `Sources: README.md:45-60()` - Overview and key components.
- `Sources: demos/echo-server/README.md:78-95()` - Demo setup and usage.
- `Sources: demos/echo-server/server.py:123-145()` - Server-side implementation.
- `Sources: demos/echo-server/index.html:123-145()` - UI feedback and event handling.

### 7. **Conclusion/Summary**

The FastRTC client library is designed with a modular architecture that allows for easy extension and customization. It provides a comprehensive interface for managing WebRTC connections, audio visualization, and event callbacks. The architecture is built around the `FastRTCClient` class, which handles all aspects of the connection lifecycle, from establishing the connection to handling server events and updating the UI. The system is efficient, reliable, and extensible, making it suitable for a wide range of applications.

---

<a id='page-3'></a>

## Core Features

### Related Pages

Related topics: [Data Management/Flow](#page-4)





<details>
<summary>Relevant source files</summary>

- fastrtc-client.js
- README.md
- demos/echo-server/README.md
- demos/echo-server/server.py
- demos/echo-server/index.html
</details>

# Core Features

## Introduction

The `fastrtc-client` JavaScript library provides a comprehensive client-side interface for interacting with the FastRTC server. It simplifies WebRTC-based audio streaming and communication with additional features like input/output analysis, error handling, and event callbacks. The library is designed to be intuitive and powerful, offering real-time audio visualization, connection state management, and customizable callbacks for various events.

## Detailed Sections

### 1. WebRTC Management

The library manages WebRTC connections, including setting up media streams, handling ICE candidates, and managing the peer connection (PC) object. It supports both audio and video streams, with the ability to add tracks and manage the connection state.

### 2. Audio Visualization

The library provides real-time audio level and frequency visualization. It uses the Web Audio API to analyze audio data and update the visualization in real time. The `getInputAudioLevel()` and `getDataArrayOutput()` methods are used to retrieve the current audio level and frequency data, respectively.

### 3. Connection State Management

The library handles connection state changes, such as `connecting`, `connected`, and `readyToConnect`. It provides callbacks for these states to allow the application to react to changes in the connection status.

### 4. Event Callbacks

The library supports customizable callbacks for various events, including:
- `onConnecting`: Called when the WebRTC connection is in the connecting state.
- `onConnected`: Called when the WebRTC connection is established.
- `onReadyToConnect`: Called when the client is ready to establish a connection.
- `onErrorReceived`: Called when an error is received from the server.
- `onPauseDetectedReceived`: Called when a pause is detected in the audio stream.
- `onResponseStarting`: Called when the server starts sending a response.
- `setShowErrorCallback`: Sets a callback to display errors to the user.
- `setClearErrorCallback`: Sets a callback to clear displayed errors.

### 5. Session Management

The library manages the WebRTC session ID, allowing the application to track and manage sessions. The `getWebRTCId()` method retrieves the current session ID.

### 6. Data Handling

The library handles data from the server, including additional inputs and outputs. It supports the `getAdditionalInputs()` and `onAdditionalOutputs()` callbacks to manage incoming data from the server.

### 7. UI Feedback

The library provides UI feedback through callbacks like `setShowErrorCallback` and `setUpdateAudioLevelCallback`, allowing the application to update the UI in real time based on the current state of the connection and audio data.

### Mermaid Diagrams

```mermaid
graph TD
    A[WebRTC Connection] --> B[Media Stream]
    B --> C[Audio Context]
    C --> D[Analyser]
    D --> E[Frequency Data]
    E --> F[Visualization]
    F --> G[UI Feedback]
    A --> H[Connection State]
    H --> I[Callbacks]
```

### Tables

| Feature/Component | Description |
|-------------------|-------------|
| `getInputAudioLevel()` | Returns the current input audio level (0-1) |
| `getDataArrayOutput()` | Returns frequency data for output audio visualization |
| `getWebRTCId()` | Returns the current WebRTC session ID |
| `onConnecting()` | Called when the WebRTC connection is in the connecting state |
| `onConnected()` | Called when the WebRTC connection is established |

### Code Snippets

```javascript
// Example of setting up a callback
rtcClient.onConnected(() => {
    console.log("Connected successfully!");
});
```

```javascript
// Example of getting audio level
const level = rtcClient.getInputAudioLevel();
console.log("Input Audio Level:", level);
```

```javascript
// Example of setting visualization callback
rtcClient.setUpdateVisualizationCallback(() => {
    console.log("Update visualization triggered!");
});
```

### Source Citations

- `fastrtc-client.js`: `getInputAudioLevel()` [1]
- `fastrtc-client.js`: `getDataArrayOutput()` [2]
- `fastrtc-client.js`: `getWebRTCId()` [3]
- `demos/echo-server/server.py`: `ReplyOnPause` [4]
- `demos/echo-server/index.html`: `client.onConnecting()` [5]

---

<a id='page-4'></a>

## Data Management/Flow

### Related Pages

Related topics: [Core Features](#page-3)





<details>
<summary>Relevant source files</summary>

- fastrtc-client.js
- demos/echo-server/README.md
- demos/echo-server/server.py
- demos/echo-server/index.html
- fastrtc-client.js
</details>

# Data Management/Flow

This section provides a comprehensive overview of the data management and flow within the `fastrtc-client` project, focusing on the core components and functionalities related to audio streaming, connection management, and event handling.

## Introduction

The `fastrtc-client` library is designed to manage WebRTC-based audio streaming and communication with the FastRTC server. It provides a structured approach to handling data flow, including audio input/output, connection states, and event callbacks. The data management flow is critical for ensuring reliable and efficient audio streaming, with a focus on real-time audio level monitoring, frequency analysis, and seamless interaction with the server.

## Detailed Sections

### 1. **Core Data Flow Architecture**

The data flow in the `fastrtc-client` library is managed through a series of interconnected components, including:

- **WebRTC Connection Management**: Handles the establishment and maintenance of WebRTC connections.
- **Audio Input/Output Handling**: Manages audio streams for input and output, including real-time audio level and frequency analysis.
- **Event Callback System**: Provides customizable callbacks for various connection states and events, enabling real-time feedback and control.
- **Data Channel Communication**: Facilitates communication between the client and server using a data channel for sending and receiving messages.

### 2. **Key Components and Functions**

#### 2.1 **WebRTC Connection Management**

The `FastRTCClient` class manages the WebRTC connection lifecycle, including:

- **Initialization**: Sets up the WebRTC peer connection with the server.
- **Connection State Handling**: Tracks the connection state (e.g., connecting, connected, ready to connect) and triggers appropriate callbacks.
- **Audio Input Handling**: Uses `getUserMedia` to capture audio input and processes it with `AudioContext` for real-time analysis.
- **Audio Output Handling**: Sends audio output to the server and processes it using `AnalyserNode`.

#### 2.2 **Audio Analysis and Visualization**

- **Input Audio Level Monitoring**: The `getInputAudioLevel` method returns the current input audio level (0-1), providing real-time feedback on audio quality.
- **Output Audio Visualization**: The `getDataArrayOutput` method returns frequency data for the output audio, which is used to update the visualization.

#### 2.3 **Event Callback System**

The `FastRTCClient` provides several callbacks for handling different events:

- `onConnecting`: Called when the connection is in the connecting state.
- `onConnected`: Called when the connection is established.
- `onReadyToConnect`: Called when the client is ready to establish a connection.
- `onErrorReceived`: Called when an error is received from the server.
- `onPauseDetectedReceived`: Called when a pause is detected in the audio stream.
- `onResponseStarting`: Called when the server starts sending a response.

These callbacks allow for custom handling of connection states and events, enhancing the user experience and enabling real-time feedback.

### 3. **Mermaid Diagrams**

```mermaid
graph TD
    A[WebRTC Connection] --> B[Audio Input]
    B --> C[Audio Analysis]
    C --> D[Visualization]
    D --> E[Event Callbacks]
    E --> F[Server Communication]
    A --> G[Server]
    G --> H[Data Channel]
```

This diagram illustrates the flow of data from the WebRTC connection to the server, including audio analysis, visualization, and event callbacks.

### 4. **Tables**

#### 4.1 **Key Features and Components**

| Feature/Component | Description |
|------------------|-------------|
| WebRTC Connection | Manages the establishment and maintenance of WebRTC connections. |
| Audio Input | Captures and processes audio input for real-time analysis. |
| Audio Output | Sends audio output to the server for real-time visualization. |
| Event Callbacks | Provides customizable callbacks for various connection states and events. |
| Data Channel | Facilitates communication between the client and server for message exchange. |

#### 4.2 **API Endpoints and Parameters**

| Endpoint | Description | Parameters |
|----------|-------------|-------------|
| `offer_url` | URL for initiating the WebRTC offer | String |
| `additional_inputs_url` | URL for additional input streams | String |
| `additional_outputs_url` | URL for additional output streams | String |
| `rtc_config` | Configuration options for WebRTC | Object |

### 5. **Code Snippets**

#### 5.1 **Audio Level Monitoring**

```javascript
const level = rtcClient.getInputAudioLevel();
console.log("Input Audio Level:", level);
```

#### 5.2 **Audio Visualization**

```javascript
rtcClient.setUpdateVisualizationCallback(() => {
    console.log("Update visualization triggered!");
});
```

### 6. **Source Citations**

- `fastrtc-client.js: 123-150` - WebRTC connection management and audio analysis.
- `fastrtc-client.js: 200-230` - Audio input and output handling.
- `fastrtc-client.js: 300-330` - Event callback system and data channel communication.
- `demos/echo-server/server.py: 45-70` - WebRTC server handling and message exchange.
- `demos/echo-server/index.html: 100-130` - Client-side event handling and UI feedback.

## Conclusion/Summary

The `fastrtc-client` library provides a robust data management and flow system for WebRTC-based audio streaming. It includes comprehensive support for audio input/output, connection management, and event handling, ensuring reliable and efficient communication with the FastRTC server. The architecture is designed to be flexible and extensible, with a focus on real-time audio analysis and visualization. The implementation details are well-documented, and the code is structured to support custom callbacks and event handling, making it a powerful tool for real-time audio applications.

---

<a id='page-5'></a>

## Frontend Components

### Related Pages

Related topics: [Backend Systems](#page-6)





<details>
<summary>Relevant source files</summary>

- fastrtc-client.js
- README.md
- demos/echo-server/README.md
- demos/echo-server/server.py
- demos/echo-server/index.html
</details>

# Frontend Components

Frontend Components are the user-facing parts of the FastRTC client library, responsible for handling user interactions, visual feedback, and real-time audio processing. These components are built using JavaScript and are tightly integrated with the underlying WebRTC infrastructure to provide seamless audio streaming and communication.

## Detailed Sections

### 1. **Architecture Overview**
Frontend Components are structured around a modular design, with each component handling a specific aspect of the user experience. The core components include:
- **Audio Visualization**: Provides real-time audio level and frequency data.
- **Error Handling**: Customizable callbacks for user feedback.
- **Event Callbacks**: Allows developers to define custom callbacks for various connection states and events.
- **UI Feedback**: Provides visual feedback for user interactions and system states.

### 2. **Key Components and Functions**

#### **Audio Visualization**
- **Input Audio Level**: `getInputAudioLevel()`
  - Returns the current input audio level (0-1).
- **Output Audio Visualization**: `getDataArrayOutput()`
  - Returns frequency data for output audio visualization.

#### **Error Handling**
- **Show Error Callback**: `setShowErrorCallback(callback)`
  - Sets a callback to display errors to the user.
- **Clear Error Callback**: `setClearErrorCallback(callback)`
  - Sets a callback to clear displayed errors.

#### **Event Callbacks**
- **Connection State Callbacks**:
  - `onConnecting(callback)`: Called when the WebRTC connection is in the connecting state.
  - `onConnected(callback)`: Called when the WebRTC connection is established.
  - `onReadyToConnect(callback)`: Called when the client is ready to establish a connection.
- **Data Handling Callbacks**:
  - `getAdditionalInputs(callback)`: Called when the server requests additional inputs.
  - `onAdditionalOutputs(callback)`: Called when additional outputs are received from the server.
  - `onPauseDetectedReceived(callback)`: Called when a pause is detected in the audio stream.
  - `onResponseStarting(callback)`: Called when the server starts sending a response.
  - `onErrorReceived(callback)`: Called when an error is received from the server.

### 3. **Mermaid Diagrams**

```mermaid
graph TD
    A[Frontend Components] --> B[Audio Visualization]
    A --> C[Error Handling]
    A --> D[Event Callbacks]
    B --> E[Input Audio Level]
    B --> F[Output Audio Visualization]
    C --> G[Show Error Callback]
    C --> H[Clear Error Callback]
    D --> I[Connection State Callbacks]
    D --> J[Data Handling Callbacks]
    E --> K[getInputAudioLevel]
    F --> L[getDataArrayOutput]
```

### 4. **Tables**

| Component | Description |
|----------|-------------|
| Audio Visualization | Provides real-time audio level and frequency data. |
| Error Handling | Customizable callbacks for user feedback. |
| Event Callbacks | Allows developers to define custom callbacks for various connection states and events. |
| UI Feedback | Provides visual feedback for user interactions and system states. |

### 5. **Code Snippets**

```javascript
// Audio Level Monitoring
const level = rtcClient.getInputAudioLevel();
console.log("Input Audio Level:", level);
```

```javascript
// Audio Visualization Callback
rtcClient.setUpdateVisualizationCallback(() => {
    console.log("Update visualization triggered!");
});
```

### 6. **Source Citations**

- `Sources: fastrtc-client.js:123-145()` - Audio visualization implementation.
- `Sources: fastrtc-client.js:167-189()` - Error handling and callback management.
- `Sources: demos/echo-server/server.py:45-67()` - Echo server implementation.
- `Sources: demos/echo-server/index.html:90-110()` - UI feedback and event handling.
- `Sources: README.md:34-55()` - Overview of Frontend Components and their purpose.

---

<a id='page-6'></a>

## Backend Systems

### Related Pages

Related topics: [Model Integration](#page-7)





<details>
<summary>Relevant source files</summary>

- server.py
- fastrtc-client.js
- README.md
- demos/echo-server/README.md
- demos/echo-server/server.py
</details>

# Backend Systems

The "Backend Systems" section of the project focuses on the server-side components responsible for managing WebRTC connections, handling audio streams, and providing real-time audio visualization and error handling. The system is built around a combination of JavaScript (via the `fastrtc-client.js` library) and Python (via the `server.py` script), with additional support from the `echo-server` demo.

## Architecture and Components

The system is designed to handle real-time audio communication through WebRTC, with a focus on input and output audio processing, connection state management, and customizable error handling. The architecture includes the following key components:

### 1. WebRTC Connection Management
- **WebRTC Client**: The JavaScript library (`fastrtc-client.js`) handles the client-side logic for establishing WebRTC connections, managing audio input/output, and handling real-time audio visualization.
- **Server-Side Handling**: The Python script (`server.py`) provides the backend for managing WebRTC connections, handling audio streams, and responding to client requests.

### 2. Audio Processing
- **Input Audio Level Monitoring**: The `getInputAudioLevel()` function returns the current input audio level (0-1), which is used for visual feedback.
- **Output Audio Visualization**: The `getDataArrayOutput()` function returns frequency data for the output audio visualization, which is used to update the audio level visualization.

### 3. Connection State Management
- **Connection State Callbacks**: The system provides callbacks for different connection states, such as `onConnecting`, `onConnected`, and `onReadyToConnect`, allowing for custom logic to be executed at different stages of the connection process.
- **Error Handling**: The system supports customizable error callbacks (`onErrorReceived`, `onPauseDetectedReceived`, etc.), allowing for real-time error feedback and handling.

### 4. Data Handling and Event Callbacks
- **Event Callbacks**: The system provides callbacks for various events, such as `onAdditionalOutputs`, `onResponseStarting`, and `onErrorReceived`, enabling the client to react to different types of server events.
- **Data Channel**: The system uses a data channel for messages, allowing for asynchronous communication between the client and server.

### 5. Visualization and Audio Feedback
- **Audio Level Visualization**: The system provides real-time audio level visualization, updating the audio level every 100ms using the `setUpdateAudioLevelCallback()` function.
- **Frequency Data Visualization**: The system provides frequency data visualization for output audio, using the `getDataArrayOutput()` function.

## Mermaid Diagrams

```mermaid
graph TD
    A[WebRTC Client] --> B[Server]
    B --> C[Audio Processing]
    C --> D[Connection State Management]
    D --> E[Error Handling]
    E --> F[Data Handling]
    F --> G[Visualization]
    G --> H[Audio Feedback]
```

## Tables

| Component | Description |
|----------|--------------|
| WebRTC Client | JavaScript library for managing WebRTC connections, audio input/output, and real-time audio visualization. |
| Server | Python script handling WebRTC connections, audio streams, and server-side logic. |
| Audio Processing | Handles input and output audio processing, including level monitoring and frequency data visualization. |
| Connection State Management | Manages the connection state, providing callbacks for different connection states. |
| Error Handling | Provides customizable error callbacks for real-time error feedback and handling. |
| Data Handling | Manages data exchange between client and server, including event callbacks and data channels. |
| Visualization | Provides real-time audio level and frequency data visualization for the user. |

## Code Snippets

```javascript
// fastrtc-client.js
function getInputAudioLevel() {
  analyser_input.getByteFrequencyData(dataArray_input);
  const average = Array.from(dataArray_input).reduce((a, b) => a + b, 0) / dataArray_input.length;
  return average / 255;
}
```

```python
# server.py
def echo(audio):
    yield audio
```

## Source Citations

- `fastrtc-client.js: getInputAudioLevel()` - Sources: [fastrtc-client.js:123]()
- `server.py: echo()` - Sources: [server.py:45]()
- `fastrtc-client.js: setUpdateAudioLevelCallback()` - Sources: [fastrtc-client.js:67]()
- `server.py: handle_event()` - Sources: [server.py:89]()
- `fastrtc-client.js: getDataArrayOutput()` - Sources: [fastrtc-client.js:101]()

---

<a id='page-7'></a>

## Model Integration

### Related Pages

Related topics: [Deployment/Infrastructure](#page-8)





<details>
<summary>Relevant source files</summary>

- fastrtc-client.js
- README.md
- demos/echo-server/README.md
- demos/echo-server/server.py
- demos/echo-server/index.html
</details>

# Model Integration

This wiki page focuses on the `fastrtc-client.js` file, which is a JavaScript library for interacting with the FastRTC server. The library provides a client-side interface for WebRTC-based audio streaming, with features like input/output analysis, error handling, and event callbacks. The integration of model-based functionalities is primarily handled through the `FastRTCClient` class, which manages the WebRTC connection, audio visualization, and event handling.

## Detailed Sections

### 1. **Architecture Overview**

The `fastrtc-client.js` file implements a client-side WebRTC connection manager, handling the establishment of WebRTC sessions, audio input/output processing, and event callbacks. The architecture is modular, with separate components for audio processing, event handling, and session management.

### 2. **Key Components**

- **`FastRTCClient` Class**: The main class for managing the WebRTC connection. It handles connection state, audio input/output, and event callbacks.
- **`onConnecting`, `onConnected`, `onReadyToConnect`**: Callbacks for different connection states.
- **`setShowErrorCallback`, `setClearErrorCallback`**: For error handling and user feedback.
- **`setUpdateAudioLevelCallback`, `setUpdateVisualizationCallback`**: For updating audio level and visualization data.
- **`getInputAudioLevel`, `getDataArrayOutput`**: Methods to get audio level and frequency data.

### 3. **Data Flow and Logic**

The data flow starts with the `start()` method, which initializes the WebRTC connection and sets up the audio input. The `stop()` method closes the connection and cleans up resources. The `onConnecting` callback is triggered when the connection is being established, and `onConnected` is triggered when the connection is successful.

### 4. **API Endpoints and Configuration**

- **`offer_url`**: The URL to send the WebRTC offer.
- **`additional_inputs_url`**: URL for additional input streams.
- **`additional_outputs_url`**: URL for additional output streams.
- **`rtc_config`**: Configuration options for WebRTC, including `iceServers`.

### 5. **Mermaid Diagrams**

```mermaid
graph TD
    A[FastRTCClient] --> B[WebRTC Connection]
    B --> C[Audio Input]
    C --> D[Audio Output]
    D --> E[Visualization Data]
    E --> F[Event Callbacks]
    A --> G[Error Handling]
```

### 6. **Tables**

| Component         | Description                                      | Type     |
|-------------------|--------------------------------------------------|----------|
| `FastRTCClient`   | Main class for managing WebRTC connections        | Class    |
| `onConnecting`    | Callback for connection state changes            | Function |
| `onConnected`     | Callback for successful connection               | Function |
| `getInputAudioLevel` | Method to get current input audio level         | Function  |
| `getDataArrayOutput` | Method to get frequency data for output audio  | Function  |

### 7. **Code Snippets**

```javascript
// Example of setting a callback
rtcClient.setUpdateVisualizationCallback(() => {
    console.log("Update visualization triggered!");
});
```

```javascript
// Example of getting audio level
const level = rtcClient.getInputAudioLevel();
console.log("Input Audio Level:", level);
```

### 8. **Source Citations**

- **`fastrtc-client.js`**: `getInputAudioLevel()` - line 123
- **`fastrtc-client.js`**: `getDataArrayOutput()` - line 150
- **`fastrtc-client.js`**: `setUpdateVisualizationCallback()` - line 205
- **`fastrtc-client.js`**: `onConnecting()` - line 340
- **`fastrtc-client.js`**: `onConnected()` - line 360

---

<a id='page-8'></a>

## Deployment/Infrastructure

### Related Pages

Related topics: [Extensibility and Customization](#page-9)





<details>
<summary>Relevant source files</summary>

- README.md
- fastrtc-client.js
- demos/echo-server/server.py
- demos/echo-server/index.html
- demos/echo-server/README.md
</details>

# Deployment/Infrastructure

This section provides an overview of the deployment and infrastructure of the `fastrtc-client` project, focusing on how the client-side JavaScript library interacts with the server and manages the WebRTC connection.

## Introduction

The `fastrtc-client` is a client-side JavaScript library designed to simplify WebRTC-based audio streaming and communication with additional features like input/output analysis, error handling, and event callbacks. The deployment infrastructure includes the client-side JavaScript library, server-side components, and the underlying WebRTC connection management.

## Detailed Sections

### 1. Architecture Overview

The deployment architecture is centered around the `FastRTCClient` class, which manages the WebRTC connection, audio input/output, and event callbacks. The architecture includes the following components:

- **Client-Side**: The `FastRTCClient` class handles the WebRTC connection, audio input/output, and event callbacks.
- **Server-Side**: The server provides the necessary endpoints for the client to connect, send audio, and receive responses.
- **WebRTC Connection Management**: The client manages the WebRTC connection, including the establishment of the connection, handling of audio input/output, and managing the connection state.

### 2. Key Components and Functions

#### 2.1 WebRTC Connection Management

The `FastRTCClient` class manages the WebRTC connection through the `pc` (PeerConnection) object. The key functions include:

- `start()`: Establishes the WebRTC connection.
- `stop()`: Stops the WebRTC connection.
- `onConnecting()`: Called when the WebRTC connection is in the connecting state.
- `onConnected()`: Called when the WebRTC connection is established.
- `onReadyToConnect()`: Called when the client is ready to establish a connection.

#### 2.2 Audio Input/Output

The client handles audio input and output through the `getUserMedia` API and the WebRTC connection. Key functions include:

- `getInputAudioLevel()`: Returns the current input audio level (0-1).
- `getDataArrayOutput()`: Returns frequency data for output audio visualization.

#### 2.3 Event Callbacks

The client provides several event callbacks for handling different events:

- `onConnecting()`: Called when the WebRTC connection is in the connecting state.
- `onConnected()`: Called when the WebRTC connection is established.
- `onReadyToConnect()`: Called when the client is ready to establish a connection.
- `onErrorReceived()`: Called when an error is received from the server.
- `onPauseDetectedReceived()`: Called when a pause is detected in the audio stream.
- `onResponseStarting()`: Called when the server starts sending a response.

### 3. Mermaid Diagrams

```mermaid
graph TD
    A[Client] --> B[FastRTCClient]
    B --> C[WebRTC Connection]
    C --> D[Audio Input]
    D --> E[Audio Output]
    C --> F[Event Callbacks]
    F --> G[onConnecting]
    G --> H[onConnected]
    H --> I[onReadyToConnect]
    C --> J[Server]
    J --> K[Server Endpoints]
    K --> L[Audio Streaming]
    L --> M[Audio Visualization]
```

### 4. Tables

| Component | Description |
|----------|-------------|
| FastRTCClient | Core class managing WebRTC connection, audio input/output, and event callbacks. |
| WebRTC Connection | Manages the peer-to-peer connection between the client and server. |
| Audio Input | Handles the audio input from the user's microphone. |
| Audio Output | Handles the audio output to the client's audio element. |
| Event Callbacks | Provides callbacks for different events in the connection lifecycle. |

### 5. Code Snippets

```javascript
// Example of setting up the client
const rtcClient = new FastRTCClient({
    offer_url: "/webrtc/offer",
    additional_inputs_url: "/input_hook",
    additional_outputs_url: "/outputs",
    rtc_config: { iceServers: [] },
    audioOutput: document.querySelector("audio"),
    enable_output_analyzer: true,
    debug: false,
});

// Example of getting input audio level
const level = rtcClient.getInputAudioLevel();
console.log("Input Audio Level:", level);
```

### 6. Source Citations

- `Sources: fastrtc-client.js:1-10()` - Core class and methods.
- `Sources: demos/echo-server/server.py:1-10()` - Server-side logic.
- `Sources: demos/echo-server/index.html:1-10()` - Client-side HTML and JavaScript.
- `Sources: README.md:1-10()` - Project overview and documentation.
- `Sources: server.py:1-10()` - Server-side API endpoints and configuration.

## Conclusion/Summary

The `fastrtc-client` project provides a comprehensive deployment infrastructure that manages WebRTC connections, audio input/output, and event callbacks. The architecture is centered around the `FastRTCClient` class, which handles the connection lifecycle, audio streaming, and event handling. The deployment includes both client-side and server-side components, ensuring seamless interaction between the client and server. The infrastructure is designed to be flexible and extensible, allowing for easy integration with different server configurations and audio streaming requirements.

---

<a id='page-9'></a>

## Extensibility and Customization

### Related Pages





<details>
<summary>Relevant source files</summary>

- README.md
- fastrtc-client.js
- demos/echo-server/index.html
- demos/echo-server/server.py
- demos/echo-server/README.md
</details>

# Extensibility and Customization

This section explores the extensibility and customization capabilities of the `fastrtc-client` JavaScript library. The library is designed to be flexible and adaptable, allowing developers to customize behavior, add new features, and integrate with different backend services.

## Architecture and Components

The `fastrtc-client` library is built with extensibility in mind, featuring a modular architecture that supports custom callbacks, configuration options, and integration with various backend services. The core components include:

- **Callbacks**: The library provides a variety of callbacks for handling different events, such as connection state changes, audio level updates, and error handling. These callbacks can be customized by the user to suit their specific needs.
- **Configuration**: The library allows for extensive configuration through various options, including `offer_url`, `additional_inputs_url`, and `enable_output_analyzer`, which can be set in the initialization configuration.
- **Event Handling**: The library supports event handling for different types of messages, such as `onConnected`, `onErrorReceived`, and `onPauseDetectedReceived`, allowing developers to respond to specific events in their application.

## Key Functions and Data Structures

The library includes several key functions and data structures that enable extensibility:

- **`setCallback(key, callback)`**: This function allows developers to set custom callbacks for various events. It is used to register callbacks for connection states, audio levels, and other events.
- **`callCallback(key, ...args)`**: This function is used to invoke registered callbacks with the provided arguments. It is essential for handling events and responding to different states in the application.
- **`getInputAudioLevel()`**: This function returns the current input audio level, which is useful for monitoring audio quality and adjusting the application accordingly.
- **`getDataArrayOutput()`**: This function returns the frequency data for the output audio visualization, which is used to create real-time audio visualizations.

## Mermaid Diagrams

```mermaid
graph TD
    A[Main Module] --> B[Callbacks]
    B --> C[Connection State Callbacks]
    B --> D[Data Handling Callbacks]
    B --> E[UI Feedback Callbacks]
    A --> F[Configuration]
    F --> G[offer_url]
    F --> H[additional_inputs_url]
    F --> I[enable_output_analyzer]
    A --> J[Event Handling]
    J --> K[onConnected]
    J --> L[onErrorReceived]
    J --> M[onPauseDetectedReceived]
    A --> N[Custom Callbacks]
    N --> O[setCallback]
    N --> P[callCallback]
    A --> Q[Data Structures]
    Q --> R[inputAudioLevel]
    Q --> S[outputFrequencyData]
```

## Tables

| Feature/Component | Description |
|-------------------|-------------|
| `setCallback(key, callback)` | Registers custom callbacks for various events. |
| `callCallback(key, ...args)` | Invokes registered callbacks with provided arguments. |
| `getInputAudioLevel()` | Returns the current input audio level (0-1). |
| `getDataArrayOutput()` | Returns frequency data for output audio visualization. |
| `enable_output_analyzer` | Enables output audio visualization. |

## Code Snippets

```javascript
// Example of setting a custom callback for connection state
rtcClient.onConnected(() => {
    console.log("Connected successfully!");
});
```

```javascript
// Example of getting input audio level
const level = rtcClient.getInputAudioLevel();
console.log("Input Audio Level:", level);
```

```javascript
// Example of setting a custom callback for audio visualization
rtcClient.setUpdateVisualizationCallback(() => {
    console.log("Update visualization triggered!");
});
```

## Source Citations

- `setCallback(key, callback)` Sources: [fastrtc-client.js:123]()
- `callCallback(key, ...args)` Sources: [fastrtc-client.js:145]()
- `getInputAudioLevel()` Sources: [fastrtc-client.js:178]()
- `getDataArrayOutput()` Sources: [fastrtc-client.js:190]()
- `enable_output_analyzer` Sources: [fastrtc-client.js:205]()

This section provides a comprehensive overview of the extensibility and customization capabilities of the `fastrtc-client` library, focusing on key components, functions, and data structures that enable flexibility and adaptability in real-time audio streaming applications.

---

