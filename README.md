# Conversational Agent App

An AI-powered conversational agent built on Databricks, combining Genie AI for natural language data querying with a clean, modern interface.

## 🎯 Features

- **Natural Language Queries**: Ask questions about your data in plain English
- **Genie AI Integration**: Powered by Databricks Genie for intelligent data analysis
- **Interactive Visualizations**: Automatic chart generation from query results
- **SQL Query Display**: View and understand the generated SQL queries
- **Conversation History**: Sidebar with chat history and session management
- **Responsive Design**: Clean, modern UI with Databricks branding
- **Real-time Feedback**: Thumbs up/down feedback system for responses

## 🏗️ Architecture

### Technology Stack
- **Frontend Framework**: Dash (Plotly)
- **Backend**: Python, Flask
- **AI/ML**: Databricks Genie API
- **Authentication**: OAuth M2M (machine-to-machine)
- **Styling**: Custom CSS with Databricks design system

### Key Components
1. **Genie Integration** (`genie_room.py`): Handles communication with Databricks Genie API
2. **Main Application** (`app.py`): Dash app with UI components and callbacks
3. **Configuration** (`app.yaml`): App deployment configuration

## 📁 Project Structure

```
conversational-agent-app/
├── app.py                    # Main Dash application
├── genie_room.py            # Genie API client
├── app.yaml                 # Databricks App configuration
├── requirements.txt         # Python dependencies
└── README.md               # This file
```

## 🚀 Setup & Deployment

### Prerequisites
- Databricks workspace
- Genie Space with appropriate permissions
- Serving endpoint for LLM (optional for insights)

### Environment Variables (Auto-configured by Databricks Apps)
- `GENIE_SPACE`: Genie space ID (from app resources)
- `SERVING_ENDPOINT_NAME`: LLM serving endpoint (optional)
- `DATABRICKS_HOST`: Auto-injected by runtime
- `DATABRICKS_CLIENT_ID`: OAuth service principal ID
- `DATABRICKS_CLIENT_SECRET`: OAuth service principal secret

### Deployment Steps

1. **Create the app directory** in your Databricks workspace:
   ```
   /Users/<your-email>/conversational-agent-app/
   ```

2. **Add required files**:
   - `app.py` - Main application
   - `genie_room.py` - Genie client
   - `app.yaml` - Configuration

3. **Configure App Resources** (in Databricks UI):
   - **Genie Space**: Add resource named `genie-space`
     - Select your Genie space
     - Permission: "Can run"
   - **Serving Endpoint** (optional): Add resource named `serving-endpoint`
     - Select your LLM endpoint
     - Permission: "Can query"

4. **Deploy**:
   - Navigate to Databricks Apps
   - Click "Create App"
   - Select app directory
   - Configure resources
   - Click "Deploy"

5. **Access**:
   - Once deployed, click "Open app"
   - Start asking questions!

## 🎨 UI Features

### Navigation Bar
- **Menu (☰)**: Toggle conversation history sidebar
- **New Chat (+)**: Start a fresh conversation
- **User Avatar**: Shows user initial

### Welcome Screen
- Gradient logo
- Welcome message
- Suggested questions to get started
- 2x2 grid layout for suggestions

### Chat Interface
- User messages: Light background with border
- Bot responses: Includes text, SQL, and visualizations
- Feedback buttons: Thumbs up/down on each response
- Query expansion: Click to view SQL queries

### Footer
- "Developed with ♥ by Harish Rapuri"
- Links: LinkedIn | GitHub
- Scrollable within content area

## 🔧 Configuration

### app.yaml
```yaml
command:
- "python"
- "app.py"

env:
- name: "SERVING_ENDPOINT_NAME"
  valueFrom: "serving-endpoint"
- name: "GENIE_SPACE"
  valueFrom: "genie-space"
```

### Customization Options

#### Welcome Messages
Edit in `app.py`:
```python
DEFAULT_WELCOME_TITLE = "Welcome to Your Data Assistant"
DEFAULT_WELCOME_DESCRIPTION = "Explore and analyze your data..."
```

#### Suggestion Questions
Modify the suggestion buttons in the layout:
```python
html.Div("Your custom question here", className="suggestion-text")
```

#### Color Scheme
Update CSS variables in `app.index_string`:
```css
--db-primary: #FF3621;      /* Primary red/orange */
--db-secondary: #00A972;    /* Green */
--db-blue: #1B3139;         /* Dark blue */
```

## 📊 Features in Detail

### Natural Language Processing
- Ask questions like: "What are the top 10 customers by revenue?"
- Genie automatically generates SQL queries
- Results displayed in tables and charts

### SQL Query Display
- Toggle to show/hide generated SQL
- Syntax-highlighted code blocks
- Copy-friendly formatting

### Data Visualization
- Automatic chart generation based on query results
- Table view for detailed data inspection
- Responsive sizing

### Conversation Management
- Multiple conversation sessions
- Click on history to resume previous chats
- New chat clears context for fresh start

### Feedback System
- Thumbs up/down on each response
- Feedback sent to Genie for improvement
- Visual confirmation of feedback

## 🐛 Troubleshooting

### Common Issues

**Error: "default auth: cannot configure default credentials"**
- **Cause**: App not using OAuth properly
- **Fix**: Ensure `WorkspaceClient()` is initialized without explicit auth
- **Verify**: Check logs for `auth_type=oauth-m2m`

**Error: "GENIE_SPACE environment variable not set"**
- **Cause**: Genie space resource not configured
- **Fix**: Add genie-space resource in app configuration with "Can run" permission

**App crashes on deploy**
- **Cause**: Syntax error or missing dependency
- **Fix**: Check logs at `/logz` for stack trace
- **Verify**: Run `python app.py` locally to test

**Queries not working**
- **Cause**: Insufficient Genie space permissions
- **Fix**: Ensure app has "Can run" (not just "Can view") on Genie space
- **Verify**: Test queries directly in Genie space

**Styling looks broken**
- **Cause**: CSS not loading or browser cache
- **Fix**: Hard refresh (Ctrl+Shift+R on Windows, Cmd+Shift+R on Mac)
- **Verify**: Check browser console for CSS errors

## 📝 Dependencies

```txt
dash
dash-bootstrap-components
pandas
plotly
databricks-sdk
python-dotenv
sqlparse
```

## 🔐 Security

- OAuth M2M authentication (no PAT tokens in code)
- Credentials auto-injected by Databricks runtime
- User isolation via workspace authentication
- Resource-level access control

## 📚 Additional Resources

- [Databricks Apps Documentation](https://docs.databricks.com/en/dev-tools/databricks-apps/index.html)
- [Databricks Genie API](https://docs.databricks.com/en/genie/index.html)
- [Dash Framework](https://dash.plotly.com/)
- [Databricks SDK for Python](https://docs.databricks.com/en/dev-tools/sdk-python.html)

## 🤝 Contributing

Feel free to fork, modify, and enhance! Suggestions:
- Add streaming responses
- Implement chat export
- Add more visualization types
- Multi-language support
- Custom theming options

## 👤 Author

**Harish Rapuri**

- LinkedIn: [linkedin.com/in/harishhrapuri](https://www.linkedin.com/in/harishhrapuri)
- GitHub: [github.com/HarishRapuri19](https://github.com/HarishRapuri19)

## 📄 License

This project is open source and available for use and modification.

## 🙏 Acknowledgments

- Databricks team for Genie AI and Apps platform
- Plotly/Dash community for the excellent framework
- All contributors and testers

---

**Built with ♥ on Databricks**
