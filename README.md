# Sui ZKLogin Implementation

A React-based implementation of Sui's ZKLogin authentication system that allows users to authenticate using traditional OAuth providers (Google, Twitch) while maintaining privacy through zero-knowledge proofs.

## 🚀 Features

- **OAuth Integration**: Support for Google and Twitch authentication
- **Zero-Knowledge Proofs**: Privacy-preserving authentication without exposing credentials
- **Sui Blockchain Integration**: Automatic wallet address generation
- **React Hooks**: Clean state management with `useZKLogin`
- **TypeScript Support**: Full type safety and IntelliSense

## 📦 Project Structure

```
ZKLogin/
├── src/
│   ├── App.tsx          # Root component with ZKLoginProvider
│   ├── Content.tsx      # Main authentication logic
│   └── main.tsx         # Application entry point
├── package.json         # Dependencies and scripts
└── README.md           # This documentation
```

## 🔧 Essential Components

### 1. Core Dependencies

The project relies on these key packages:

- `react-sui-zk-login-kit` (v1.1.9) - Main React integration library
- `@mysten/sui/zklogin` - Sui's ZKLogin utilities
- `@mysten/sui/client` - Sui blockchain client

### 2. Application Architecture

#### **App.tsx** - Root Component

```tsx
function App() {
  return (
    <ZKLoginProvider client={suiClient}>
      <Content />
    </ZKLoginProvider>
  );
}
```

**Essential Functions:**

- Wraps the application with `ZKLoginProvider`
- Initializes Sui client connection to devnet
- Provides blockchain context to child components

#### **Content.tsx** - Main Authentication Logic

```tsx
export const Content = () => {
  const { encodedJwt, userSalt, setUserSalt, address, logout } = useZKLogin();

  useEffect(() => {
    if (encodedJwt) {
      // Handle JWT processing and salt generation
      const requestMock = new Promise((resolve): void =>
        resolve(localStorage.getItem("userSalt") || generateRandomness())
      );

      requestMock.then((salt) => setUserSalt(String(salt)));
    }
  }, [encodedJwt]);

  return <ZKLogin providers={providers} proverProvider={SUI_PROVER_ENDPOINT} />;
};
```

**Essential Functions:**

- Manages authentication state using `useZKLogin` hook
- Handles JWT processing and user salt generation
- Renders the ZKLogin component with provider configuration

### 3. Authentication Flow Components

#### **OAuth Provider Configuration**

```tsx
const providers = {
  google: {
    clientId:
      "648851101099-uit5tqa2gf0nr1vvpjorc87k2u4minip.apps.googleusercontent.com",
    redirectURI: "https://demo.react-sui-zk-login.com",
  },
  twitch: {
    clientId: "ltu7mhvfj4l04maulcjcqx1wm5e5zh",
    redirectURI: "https://demo.react-sui-zk-login.com",
  },
};
```

**Essential Functions:**

- Defines supported OAuth providers (Google, Twitch)
- Configures client IDs and redirect URIs
- Enables social login integration

#### **Prover Configuration**

```tsx
const SUI_PROVER_ENDPOINT = "https://prover-dev.mystenlabs.com/v1";
```

**Essential Functions:**

- Points to Sui's ZK proof generation service
- Handles zero-knowledge proof computation
- Ensures privacy-preserving authentication

### 4. Key Authentication States

The `useZKLogin` hook provides these essential states:

- `encodedJwt` - Encoded JSON Web Token from OAuth provider
- `userSalt` - Random salt for user privacy
- `setUserSalt` - Function to set user salt
- `address` - Generated Sui wallet address
- `logout` - Function to clear authentication state

## 🔐 Privacy and Security Features

### **Salt Generation**

```tsx
const requestMock = new Promise((resolve): void =>
  resolve(localStorage.getItem("userSalt") || generateRandomness())
);
```

**Essential Functions:**

- Generates random salt for user privacy
- Persists salt in localStorage for session continuity
- Ensures unique wallet addresses per user

### **JWT Processing**

```tsx
if (encodedJwt) {
  // Process OAuth JWT tokens
  // Extract issuer information for salt retrieval
  // Trigger salt generation workflow
}
```

**Essential Functions:**

- Processes OAuth JWT tokens securely
- Extracts issuer information for salt retrieval
- Triggers salt generation workflow

## 🔄 Technical Architecture

### **Data Flow:**

1. User initiates OAuth login through `ZKLogin` component
2. OAuth provider returns JWT token
3. `useZKLogin` hook captures the JWT
4. Salt generation/retrieval process begins
5. ZK proof is generated using Sui prover
6. Unique wallet address is created
7. User can interact with Sui blockchain

### **Privacy Features:**

- **Zero-Knowledge Proofs**: User credentials never leave their device
- **Salt Randomization**: Each user gets unique wallet address
- **JWT Processing**: Secure token handling without exposing sensitive data
- **Prover Integration**: Offloads complex cryptographic computations

### **Integration Points:**

- **OAuth Providers**: Google, Twitch authentication
- **Sui Blockchain**: Devnet connection for testing
- **ZK Prover**: Mysten Labs prover service
- **React State Management**: Hook-based state management

## 🛠️ Installation & Setup

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd ZKLogin

# Install dependencies
npm install

# Start development server
npm run dev
```

### Environment Configuration

Create a `.env` file in the root directory:

```env
# OAuth Provider Configuration
GOOGLE_CLIENT_ID=your_google_client_id
TWITCH_CLIENT_ID=your_twitch_client_id
REDIRECT_URI=your_redirect_uri

# Sui Configuration
SUI_FULLNODE_URL=https://fullnode.devnet.sui.io/
SUI_PROVER_ENDPOINT=https://prover-dev.mystenlabs.com/v1
```

## 📚 Usage

### Basic Implementation

```tsx
import { ZKLoginProvider } from "react-sui-zk-login-kit";
import { SuiClient } from "@mysten/sui/client";

const suiClient = new SuiClient({ url: "https://fullnode.devnet.sui.io/" });

function App() {
  return (
    <ZKLoginProvider client={suiClient}>
      <YourApp />
    </ZKLoginProvider>
  );
}
```

### Using the ZKLogin Hook

```tsx
import { useZKLogin } from "react-sui-zk-login-kit";

function MyComponent() {
  const { encodedJwt, userSalt, address, logout } = useZKLogin();

  // Access authentication state
  console.log("User address:", address);
  console.log("JWT:", encodedJwt);

  return (
    <div>
      {address ? (
        <button onClick={logout}>Logout</button>
      ) : (
        <ZKLogin providers={providers} />
      )}
    </div>
  );
}
```

## 🔧 Development

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run lint` - Run ESLint
- `npm run preview` - Preview production build

### Testing

```bash
# Run tests
npm test

# Run tests in watch mode
npm run test:watch
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:

- Create an issue in the repository
- Check the [Sui Documentation](https://docs.sui.io/)
- Visit the [Sui Discord](https://discord.gg/sui)

## 🔗 Related Links

- [Sui Documentation](https://docs.sui.io/)
- [ZKLogin Technical Specification](https://docs.sui.io/learn/zklogin)
- [React Sui ZK Login Kit](https://github.com/mystenlabs/react-sui-zk-login-kit)
- [Sui Blockchain](https://sui.io/)
