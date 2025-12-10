# VectorShift Frontend Technical Assessment - Solution

## 🎯 Overview

This project is a complete implementation of the VectorShift Frontend Technical Assessment, featuring a modern, beautiful pipeline builder with advanced node abstraction, dynamic text processing, and backend integration.

## ✨ Features Implemented

### Part 1: Node Abstraction ✅
Created a flexible `BaseNode` component that allows rapid creation of new nodes with minimal code:
- **BaseNode.js**: Core abstraction handling layout, handles, styling
- **5 New Nodes Created**:
  - 🔍 **Filter Node**: Conditional data filtering
  - 🌐 **API Node**: HTTP API calls
  - 🔗 **Merge Node**: Combine multiple inputs
  - ⏱️ **Delay Node**: Time-based delays
  - 🔄 **Transform Node**: Data transformations

### Part 2: Styling ✅
- **Tailwind CSS** integration for modern, responsive design
- **Gradient backgrounds** for visual appeal
- **Glassmorphism effects** with backdrop blur
- **Smooth animations** and hover effects
- **Consistent color scheme** across all components
- **Professional UI/UX** with icons and visual hierarchy

### Part 3: Text Node Logic ✅
Advanced Text Node with:
- **Dynamic Resizing**: Width and height adjust based on content
- **Variable Detection**: Automatically detects `{{variableName}}` patterns
- **Dynamic Handles**: Creates input handles for each detected variable
- **Visual Feedback**: Shows variable count and list
- **Real-time Updates**: Instant response to text changes

### Part 4: Backend Integration ✅
- **FastAPI Backend**: Complete implementation with CORS support
- **DAG Detection**: Cycle detection algorithm using DFS
- **Pipeline Analysis**: Returns node count, edge count, and DAG status
- **Beautiful Alerts**: User-friendly result display
- **Error Handling**: Graceful error messages

## 🚀 Getting Started

### Prerequisites
- Node.js (v14+)
- Python (v3.8+)
- npm or yarn

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

The frontend will run on `http://localhost:3000`

### Backend Setup

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

The backend will run on `http://localhost:8000`

## 📦 Dependencies

### Frontend
- React 18.2.0
- ReactFlow 11.8.3
- Tailwind CSS 3.x
- Axios (for API calls)
- Zustand (state management)

### Backend
- FastAPI 0.104.1
- Uvicorn 0.24.0
- Pydantic 2.5.0

## 🎨 Node Types

### Original Nodes (Refactored)
1. **Input Node** 📥 - Data input with type selection
2. **Output Node** 📤 - Data output with type selection
3. **LLM Node** 🤖 - Language model processing
4. **Text Node** 📝 - Advanced text with variables

### New Nodes (Demonstrating Abstraction)
5. **Filter Node** 🔍 - Conditional filtering
6. **API Node** 🌐 - HTTP requests
7. **Merge Node** 🔗 - Data combination
8. **Delay Node** ⏱️ - Time delays
9. **Transform Node** 🔄 - Data transformation

## 🏗️ Architecture

### Node Abstraction Pattern
```javascript
const config = {
  title: 'Node Name',
  icon: '🎯',
  color: 'bg-gradient-to-br from-blue-500 to-purple-600',
  inputs: [{ id: 'input1', label: 'Input 1' }],
  outputs: [{ id: 'output1', label: 'Output 1' }],
  content: ({ id, data }) => <YourComponent />
};

return <BaseNode id={id} data={data} config={config} />;
```

### DAG Detection Algorithm
- Uses Depth-First Search (DFS)
- Tracks visited nodes and recursion stack
- Detects cycles by checking if a node is in the recursion stack
- Returns `true` if no cycles found (valid DAG)

## 🎯 Key Highlights

1. **Scalable Architecture**: Adding new nodes takes ~20 lines of code
2. **Modern UI/UX**: Professional design with Tailwind CSS
3. **Smart Text Node**: Auto-resizing with variable detection
4. **Robust Backend**: Proper DAG validation with cycle detection
5. **Type Safety**: Pydantic models for API validation
6. **Error Handling**: Comprehensive error messages
7. **Responsive Design**: Works on all screen sizes

## 📝 Usage

1. **Drag nodes** from the palette onto the canvas
2. **Connect nodes** by dragging from output handles to input handles
3. **Configure nodes** by editing their properties
4. **Use variables** in Text nodes with `{{variableName}}` syntax
5. **Submit pipeline** to analyze structure and validate DAG

## 🔧 Technical Details

### Variable Detection Regex
```javascript
/\{\{(\s*[a-zA-Z_$][a-zA-Z0-9_$]*\s*)\}\}/g
```
Matches valid JavaScript variable names in double curly brackets.

### DAG Detection
- Time Complexity: O(V + E) where V = nodes, E = edges
- Space Complexity: O(V) for visited and recursion stack
- Algorithm: DFS-based cycle detection

## 🎨 Color Palette
- Input: Green to Cyan gradient
- Output: Pink to Rose gradient
- LLM: Purple to Indigo gradient
- Text: Amber to Orange gradient
- Filter: Yellow to Amber gradient
- API: Blue to Cyan gradient
- Merge: Red to Pink gradient
- Delay: Violet to Purple gradient
- Transform: Teal to Emerald gradient

## 📄 License
This project is created for the VectorShift technical assessment.

## 👨‍💻 Author
Vishal Payyawar

---


