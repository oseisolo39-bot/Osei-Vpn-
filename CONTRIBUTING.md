# 🤝 Contributing to Osei VPN

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to the Osei VPN project.

## 📋 Code of Conduct

We are committed to providing a welcoming and inclusive environment for all contributors. Please be respectful and constructive in your interactions.

## 🚀 Getting Started

### Prerequisites
- Android Studio 2023.3 or newer
- JDK 11 or higher
- Git

### Setting Up Development Environment

1. **Fork the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Osei-Vpn-.git
   cd Osei-Vpn-
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Set up Android Studio**
   - Open the `android` directory
   - Wait for Gradle sync to complete

## 🔄 Development Workflow

### Branch Naming Convention
- `feature/feature-name` - New features
- `bugfix/issue-name` - Bug fixes
- `hotfix/urgent-fix` - Critical fixes
- `docs/documentation-title` - Documentation updates
- `refactor/refactor-name` - Code refactoring

### Commit Message Format
Follow the conventional commits specification:
\`\`\`
<type>(<scope>): <subject>

<body>

<footer>
\`\`\`

**Types:**
- \`feat:\` - A new feature
- \`fix:\` - A bug fix
- \`docs:\` - Documentation changes
- \`style:\` - Code style changes (formatting, missing semicolons, etc.)
- \`refactor:\` - Code refactoring
- \`perf:\` - Performance improvements
- \`test:\` - Adding or updating tests
- \`chore:\` - Build process, dependencies, tools

**Examples:**
\`\`\`
feat(home): add glowing connect button animation

fix(vpn-service): resolve connection timeout issue

docs(readme): update installation instructions
\`\`\`

## 💻 Code Style

### Kotlin Style Guide
- Follow [Kotlin official style guide](https://kotlinlang.org/docs/coding-conventions.html)
- Use meaningful variable and function names
- Maximum line length: 120 characters
- Use 4 spaces for indentation

### Android Best Practices
- Follow MVVM architecture
- Use Jetpack Compose for UI
- Implement proper error handling
- Add appropriate logging

### Code Examples

**Good:**
\`\`\`kotlin
class HomeViewModel(
    private val vpnUseCase: VpnUseCase
) : ViewModel() {
    
    private val _uiState = MutableStateFlow<HomeUiState>(HomeUiState.Initial)
    val uiState = _uiState.asStateFlow()
    
    fun connectVpn() {
        viewModelScope.launch {
            _uiState.value = HomeUiState.Loading
            try {
                vpnUseCase.connect()
                _uiState.value = HomeUiState.Connected
            } catch (e: Exception) {
                _uiState.value = HomeUiState.Error(e.message ?: "Unknown error")
            }
        }
    }
}
\`\`\`

**Avoid:**
\`\`\`kotlin
class HomeVM(var uc: UC) {
    var state = MutableStateFlow(null)
    
    fun connect() {
        // Complex logic mixed with business logic
    }
}
\`\`\`

## ✅ Testing

### Writing Tests
- Write unit tests for all business logic
- Write UI tests for critical user flows
- Aim for at least 70% code coverage

\`\`\`bash
# Run all tests
cd android
./gradlew test

# Run with coverage
./gradlew testDebugUnitTestCoverage

# Run instrumented tests
./gradlew connectedAndroidTest
\`\`\`

### Test Structure
\`\`\`kotlin
class VpnServiceTest {
    
    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()
    
    private lateinit var vpnService: VpnService
    
    @Before
    fun setup() {
        vpnService = VpnService()
    }
    
    @Test
    fun testVpnConnection() {
        // Arrange
        val server = Server("US", "us.vpn.com")
        
        // Act
        vpnService.connect(server)
        
        // Assert
        assertTrue(vpnService.isConnected)
    }
}
\`\`\`

## 📝 Documentation

### Code Documentation
- Add KDoc comments to public functions and classes
- Explain complex logic with inline comments
- Keep documentation up-to-date with code changes

\`\`\`kotlin
/**
 * Connects to a VPN server with retry logic.
 *
 * @param server The VPN server to connect to
 * @param retryCount Maximum number of retry attempts (default: 3)
 * @return Flow that emits connection status updates
 * @throws VpnException if connection fails after all retries
 */
fun connectToServer(
    server: Server,
    retryCount: Int = 3
): Flow<ConnectionStatus> = flow {
    // Implementation
}
\`\`\`

### README Updates
- Keep README.md up-to-date with new features
- Add screenshots for UI changes
- Update installation instructions if needed

## 🔍 Pull Request Process

1. **Create a descriptive PR title**
   \`\`\`
   [FEATURE] Add biometric authentication
   [BUGFIX] Fix VPN connection timeout
   [DOCS] Update installation guide
   \`\`\`

2. **Fill out the PR template**
   - Describe changes clearly
   - Link related issues
   - Add screenshots for UI changes
   - List testing performed

3. **Ensure checks pass**
   - ✅ Build succeeds
   - ✅ All tests pass
   - ✅ No lint errors
   - ✅ Code coverage maintained

4. **Request review**
   - Ask maintainers for review
   - Respond to feedback promptly
   - Update PR based on comments

5. **Merge**
   - Use "Squash and merge" for feature branches
   - Delete branch after merge

## 🐛 Bug Reporting

### Before Reporting
- Check if bug already exists
- Try to reproduce on latest version
- Gather device and app information

### Report Template
Use the bug report template and include:
- Clear description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Device details and logs
- Screenshots or screen recordings

## 📚 Additional Resources

- [Android Documentation](https://developer.android.com/)
- [Jetpack Compose Documentation](https://developer.android.com/jetpack/compose)
- [Kotlin Documentation](https://kotlinlang.org/docs)
- [VPN on Android](https://developer.android.com/reference/android/net/VpnService)

## ❓ Questions?

- Open a discussion for questions
- Ask in the issue comments
- Reach out to maintainers

## 📄 License

By contributing, you agree that your contributions will be licensed under the CC0 1.0 Universal license.

---

**Thank you for contributing to Osei VPN! 🎉**
