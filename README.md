# Chess Position Analyzer Boilerplate

A real-time FAST chess position analyzer that creates a transparent overlay window for analyzing positions on Chess.com and Lichess.org using the Stockfish engine.

## Features

- **Real-time Analysis**: Analyze chess positions instantly with hotkeys
- **Transparent Overlay**: Semi-transparent window that doesn't interfere with gameplay
- **Multi-site Support**: Works with Chess.com and Lichess.org
- **Color Selection**: Set whether you're playing as White or Black
- **Fast Performance**: Optimized for quick analysis with persistent Chrome connection
- **Hotkey Controls**: Global hotkeys work from any application

## Requirements

## System Requirements
- **Operating System**: Windows (uses Windows-specific APIs)
- **Python**: 3.7 or higher

## Python Packages

Install these packages using pip:

```bash
pip install tkinter pywin32 keyboard pillow requests selenium webdriver-manager pathlib
```

Or create a `requirements.txt` file:

```txt
pywin32>=306
keyboard>=0.13.5
Pillow>=9.0.0
requests>=2.25.1
selenium>=4.0.0
webdriver-manager>=3.8.0
```

Then install with:
```bash
pip install -r requirements.txt
```

## Individual Package Descriptions

### Core Python Packages
- **tkinter** - GUI framework (usually comes with Python)
- **pywin32** - Windows API access for window management and transparency effects
- **keyboard** - Global hotkey detection
- **ctypes** - Low-level Windows API calls (built-in Python module)

### Image Processing
- **Pillow (PIL)** - Image manipulation and screen capture

### Web Interaction
- **requests** - HTTP requests for chess analysis API
- **selenium** - Web browser automation for chess board reading
- **webdriver-manager** - Automatic ChromeDriver management

### Additional Built-in Modules Used
- **json**, **os**, **sys**, **time**, **pathlib** - Standard Python libraries

## External Dependencies

### Chrome Browser Setup
1. **Google Chrome** must be installed
2. **ChromeDriver** - Either:
   - Let webdriver-manager handle it automatically, OR
   - Download manually from [ChromeDriver Downloads](https://chromedriver.chromium.org/) and place `chromedriver.exe` in the script directory

### Chrome Debug Mode Setup
The app requires Chrome to run in debug mode. Start Chrome with:

```bash
chrome.exe --remote-debugging-port=9222 --user-data-dir="C:\temp\chrome_debug"
```

Or create a batch file `start_chrome_debug.bat`:
```batch
@echo off
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="C:\temp\chrome_debug"
```

## Supported Chess Sites
- Chess.com
- Lichess.org

## API Dependencies
- **Stockfish Online API** - Used for position analysis (requires internet connection)
  - API URL: `https://stockfish.online/api/s/v2.php`
  - No API key required

## Installation Steps

1. **Install Python** (3.7+) from [python.org](https://python.org)

2. **Install required packages**:
   ```bash
   pip install pywin32 keyboard pillow requests selenium webdriver-manager
   ```

3. **Install Google Chrome** if not already installed

4. **Run the application**:
   ```bash
   python chess_analyzer.py
   ```

5. **Start Chrome in debug mode** (in a separate command prompt):
   ```bash
   chrome.exe --remote-debugging-port=9222 --user-data-dir="C:\temp\chrome_debug"
   ```

6. **Navigate to a chess site** (Chess.com or Lichess.org) and open a game

7. **Use hotkeys**:
   - `Ctrl+Alt+S` - Analyze position
   - `Ctrl+Alt+W` - Set playing as White
   - `Ctrl+Alt+B` - Set playing as Black
   - `Ctrl+Alt+C` - Connect to Chrome
   - `Ctrl+Alt+H` - Toggle overlay visibility
   - `Ctrl+Alt+Q` - Quit

## Potential Issues & Solutions

### Common Installation Issues
- **pywin32 installation**: If you get errors, try `pip install --upgrade pywin32` or install from conda
- **Keyboard package conflicts**: May conflict with other keyboard monitoring software
- **Windows permissions**: Run as administrator if you encounter permission issues

### Runtime Issues
- **Chrome connection failed**: Ensure Chrome is running in debug mode on port 9222
- **No pieces found**: Make sure you're on Chess.com or Lichess.org with an active game
- **Hotkeys not working**: Check for conflicts with other applications

### Security Notes
- The app uses `WS_EX_TRANSPARENT` and `WDA_EXCLUDEFROMCAPTURE` to prevent screen capture
- Requires elevated privileges for global hotkey detection
- Creates a transparent overlay window that appears on top of other applications

## Screenshots

The application creates a semi-transparent overlay window showing:
- Current playing color (White/Black)
- Chrome connection status
- Real-time analysis results including:
  - Position evaluation
  - Best move suggestions
  - Tactical lines
  - Mate threats

## Troubleshooting

### Chrome Won't Connect
If you can't connect to Chrome:
1. Make sure Chrome is completely closed first: `taskkill /f /im chrome.exe`
2. Start Chrome in debug mode: `chrome.exe --remote-debugging-port=9222 --user-data-dir="C:\temp\chrome_debug"`
3. Press `Ctrl+Alt+C` in the analyzer to connect

### No Analysis Results
- Ensure you're on Chess.com or Lichess.org with an active game or puzzle
- Check that pieces are visible on the board
- Verify internet connection for Stockfish API access

### Hotkeys Not Working
- Run the application as Administrator
- Check for conflicts with other applications using the same hotkey combinations
- Ensure the application window is running (check system tray)

## Contributing

This is an educational project demonstrating:
- Windows API programming with Python
- Web scraping and browser automation
- Real-time chess position analysis
- Transparent overlay window creation

## Disclaimer

This tool is for educational and analysis purposes. Please ensure compliance with the terms of service of chess websites when using automated tools.

## License

Educational use only. Use responsibly and in accordance with chess site terms of service.
