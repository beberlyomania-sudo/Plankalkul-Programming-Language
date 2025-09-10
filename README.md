<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Plankalkül</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap');
        @import url('https://fonts.googleapis.com/css2?family=Roboto+Mono:wght@400&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            color: #1f2937;
            padding: 0;
            margin: 0;
            overflow: hidden;
        }
        .plankalkul-grid {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            border-top: 1px solid #d1d5db;
            border-left: 1px solid #d1d5db;
        }
        .plankalkul-cell {
            min-height: 30px;
            border-right: 1px solid #d1d5db;
            border-bottom: 1px solid #d1d5db;
            padding: 0.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            font-size: 0.875rem;
            white-space: pre;
        }
        .plankalkul-cell.label {
            background-color: #e5e7eb;
            font-weight: 600;
        }
        /* Style for the editor and line numbers */
        #editor-container {
            font-family: 'Roboto Mono', monospace;
            font-size: 1rem;
            line-height: 1.5rem;
            display: flex;
            flex-grow: 1;
            overflow: hidden;
        }
        #line-numbers {
            background-color: #e5e7eb;
            color: #6b7280;
            text-align: right;
            padding: 1rem 0.75rem;
            overflow-y: hidden;
            border-right: 1px solid #d1d5db;
            user-select: none;
            flex-shrink: 0;
            white-space: pre;
        }
        #editor {
            flex-grow: 1;
            padding: 1rem;
            border: none;
            outline: none;
            background-color: #ffffff;
            color: #1f2937;
            resize: none;
            overflow: auto;
            white-space: pre;
        }
        #notification {
            position: fixed;
            top: 2rem;
            left: 50%;
            transform: translateX(-50%);
            color: white;
            padding: 0.75rem 1.5rem;
            border-radius: 0.5rem;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            z-index: 100;
            transition: opacity 0.3s ease-in-out;
            opacity: 0;
            visibility: hidden;
        }
        #notification.visible {
            opacity: 1;
            visibility: visible;
        }
    </style>
</head>
<body>
    <!-- Full-screen text editor UI with header -->
    <div id="editor-ui" class="flex flex-col h-screen w-screen">
        <!-- Header -->
        <div class="flex-shrink-0 p-2 bg-blue-700 shadow flex justify-end items-center space-x-2">
            <!-- Open File Button -->
            <button id="openBtn" class="w-12 h-12 bg-gray-300 text-gray-800 flex items-center justify-center rounded-full hover:bg-gray-400 transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-gray-500 shadow-md">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-6 h-6">
                    <path d="M2.25 10.5a8.25 8.25 0 1118 0v.138c0 2.97-1.614 5.703-4.452 7.126-1.56.78-3.103 1.558-3.927 1.956a2.625 2.625 0 01-3.167 0 3.375 3.375 0 00-4.108-1.764c-.75-.411-1.28-1.503-1.28-2.61v-.138z" />
                    <path d="M12.75 16.055A4.502 4.502 0 0113.5 14.25H21a.75.75 0 00.75-.75V7.5a.75.75 0 00-.75-.75h-3.379a2.25 2.25 0 01-1.664-.673 2.25 2.25 0 00-1.074-1.074 2.25 2.25 0 01-.673-1.664V3a.75.75 0 00-.75-.75h-7.5a.75.75 0 00-.75.75v1.517m7.5 11.183V15.75a.75.75 0 00-.75-.75h-3.75a.75.75 0 00-.75.75v.75m1.5-1.5h1.5m-1.5 0v1.5m1.5-1.5h-1.5" />
                </svg>
            </button>
            <input type="file" id="fileInput" class="hidden" accept=".plankalkul">
            
            <!-- Save Button -->
            <button id="saveBtn" class="w-12 h-12 bg-gray-300 text-gray-800 flex items-center justify-center rounded-full hover:bg-gray-400 transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-gray-500 shadow-md">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-6 h-6">
                    <path d="M11.25 4.5a.75.75 0 01.75.75v5.94l1.72-1.72a.75.75 0 111.06 1.06l-3 3a.75.75 0 01-1.06 0l-3-3a.75.75 0 111.06-1.06l1.72 1.72V5.25a.75.75 0 01.75-.75z" />
                    <path d="M9 14.25a.75.75 0 00-1.5 0v3.75h9v-3.75a.75.75 0 00-1.5 0v2.25H9v-2.25z" />
                </svg>
            </button>
            <!-- Run Button -->
            <button id="runBtn" class="w-12 h-12 bg-blue-600 text-white flex items-center justify-center rounded-full hover:bg-blue-700 transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-blue-500 shadow-md">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-6 h-6">
                    <path fill-rule="evenodd" d="M15 3.75a3.75 3.75 0 00-3.75 3.75v3.75a3.75 3.75 0 003.75 3.75H17.25a3.75 3.75 0 003.75-3.75V7.5a3.75 3.75 0 00-3.75-3.75H15zM7.5 15.75a3.75 3.75 0 00-3.75 3.75v3.75a.75.75 0 01-1.5 0V19.5a5.25 5.25 0 015.25-5.25H15.75a.75.75 0 010 1.5H7.5z" clip-rule="evenodd" />
                    <path d="M12 11.25H7.5a.75.75 0 010-1.5H12a.75.75 0 010 1.5zM12 7.5H7.5a.75.75 0 010-1.5H12a.75.75 0 010 1.5z" />
                </svg>
            </button>
        </div>
        <!-- Editor Container -->
        <div id="editor-container">
            <div id="line-numbers"></div>
            <textarea id="editor">| + Z  C ⇒ Z
| V   2  1   1
| S 8.0 8.0 8.0</textarea>
        </div>
    </div>

    <!-- Notification -->
    <div id="notification"></div>

    <!-- Visualizer is hidden by default -->
    <div id="visualizer" class="hidden fixed inset-0 flex flex-col justify-center items-center p-8 bg-white z-50">
        <!-- Back Button -->
        <button id="backBtn" class="absolute top-4 left-4 w-12 h-12 bg-gray-300 text-gray-800 flex items-center justify-center rounded-full hover:bg-gray-400 transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-gray-500 shadow-md">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-6 h-6">
                <path fill-rule="evenodd" d="M12 2.25c-5.385 0-9.75 4.365-9.75 9.75s4.365 9.75 9.75 9.75 9.75-4.365 9.75-9.75S17.385 2.25 12 2.25zm.53 8.22a.75.75 0 000 1.06l-2.25 2.25a.75.75 0 001.06-1.06l-1.72-1.72H16.5a.75.75 0 000-1.5h-2.38l1.72-1.72a.75.75 0 00-1.06-1.06l-2.25 2.25z" clip-rule="evenodd" />
            </svg>
        </button>
        <div id="grid-container" class="w-full max-w-xl">
            <!-- Grid cells or a message will be displayed here -->
        </div>
    </div>

<script>
window.onload = function() {
    const runBtn = document.getElementById('runBtn');
    const saveBtn = document.getElementById('saveBtn');
    const openBtn = document.getElementById('openBtn');
    const fileInput = document.getElementById('fileInput');
    const backBtn = document.getElementById('backBtn');
    const editorUI = document.getElementById('editor-ui');
    const visualizer = document.getElementById('visualizer');
    const editor = document.getElementById('editor');
    const gridContainer = document.getElementById('grid-container');
    const lineNumbers = document.getElementById('line-numbers');
    const notification = document.getElementById('notification');
    
    // Sync line numbers with editor content
    function updateLineNumbers() {
        const lines = editor.value.split('\n');
        const count = lines.length;
        lineNumbers.textContent = Array.from({ length: count }, (_, i) => i + 1).join('\n');
    }
    
    // Sync editor scroll with line numbers scroll
    editor.addEventListener('scroll', () => {
        lineNumbers.scrollTop = editor.scrollTop;
    });

    // Update line numbers on editor input and paste
    editor.addEventListener('input', updateLineNumbers);
    editor.addEventListener('paste', updateLineNumbers);
    
    // Initial update on load
    updateLineNumbers();

    runBtn.addEventListener('click', () => {
        editorUI.classList.add('hidden');
        visualizer.classList.remove('hidden');
        simulateExecution();
    });

    saveBtn.addEventListener('click', () => {
        const content = editor.value;
        const blob = new Blob([content], { type: 'application/octet-stream' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'plankalkul_code.plankalkul';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        showNotification('File saved successfully!', 'bg-green-500');
    });

    openBtn.addEventListener('click', () => {
        fileInput.click();
    });

    fileInput.addEventListener('change', (e) => {
        const file = e.target.files[0];
        if (!file) {
            return;
        }

        if (file.name.endsWith('.plankalkul')) {
            const reader = new FileReader();
            reader.onload = (event) => {
                editor.value = event.target.result;
                updateLineNumbers();
                showNotification('File imported successfully!', 'bg-green-500');
            };
            reader.readAsText(file);
        } else {
            showNotification('Unable to import file!', 'bg-red-500');
        }
    });

    backBtn.addEventListener('click', () => {
        visualizer.classList.add('hidden');
        editorUI.classList.remove('hidden');
        editor.scrollTop = 0;
        lineNumbers.scrollTop = 0;
    });

    function showNotification(message, bgColor) {
        notification.textContent = message;
        notification.className = `visible ${bgColor} text-white px-6 py-3 rounded-lg shadow-lg transition-opacity duration-300`;
        setTimeout(() => {
            notification.classList.remove('visible');
        }, 3000);
    }

    function simulateExecution() {
        gridContainer.innerHTML = '';
        gridContainer.className = 'w-full max-w-xl';

        const content = editor.value.trim();
        const lines = content.split('\n');
        const firstLineTrimmed = lines[0].trim();

        // Specific check for the variable assignment code
        if (firstLineTrimmed.includes('+ Z  C')) {
             const output = document.createElement('div');
            output.textContent = 'Result: Z1 = Z2 + C1';
            output.className = 'text-center text-4xl font-bold text-gray-800 p-8';
            gridContainer.appendChild(output);
            return;
        }
        
        // Specific check for the "Hello, world!" print code
        const printCode = "R1.1(V0[:sig]) => R0 R1.2(V0[:m x sig]) => R0 0 => i | m + 1 => j [W [ i < j -> [ R1.1(V0[i: m x sig]) => R0 | i + 1 => i ] ] ] END R1.3() => R0 'H';'e';'l';'l';'o';',';' ';'w';'o';'r';'l';'d';'!' => Z0[: m x sig] R1.2(Z0) => R0 END";
        if (content === printCode.trim()) {
            const output = document.createElement('div');
            output.textContent = 'Hello, world!';
            output.className = 'text-center text-4xl font-bold text-gray-800 p-8';
            gridContainer.appendChild(output);
            return;
        }

        if (content.includes('|')) {
            const gridData = lines.map(line => line.split('|').map(cell => cell.trim()));
            
            let maxCols = 0;
            gridData.forEach(row => {
                if (row.length > maxCols) {
                    maxCols = row.length;
                }
            });

            gridContainer.classList.add('plankalkul-grid');
            gridContainer.style.gridTemplateColumns = `repeat(${maxCols}, 1fr)`;

            gridData.forEach(row => {
                row.forEach((cellText, colIndex) => {
                    const cell = document.createElement('div');
                    cell.className = 'plankalkul-cell';
                    if (colIndex === 0 && cellText === '') {
                        cell.textContent = ' '; // Prevents first cell from being completely empty
                    } else if (colIndex === 0) {
                        cell.classList.add('label');
                        cell.textContent = cellText;
                    } else {
                        cell.textContent = cellText;
                    }
                    gridContainer.appendChild(cell);
                });
                for (let i = row.length; i < maxCols; i++) {
                    const emptyCell = document.createElement('div');
                    emptyCell.className = 'plankalkul-cell';
                    gridContainer.appendChild(emptyCell);
                }
            });
        } else if (content.includes('V') || content.includes('Z') || content.includes('R') || content.includes('C')) {
            const pre = document.createElement('pre');
            pre.textContent = content;
            pre.className = 'p-4 text-left text-gray-800 text-lg overflow-auto';
            gridContainer.appendChild(pre);
        } else {
            const message = document.createElement('p');
            message.textContent = 'Please use the "|" symbol to define a grid or include one of the main letters (V, Z, R, C).';
            message.className = 'text-center text-gray-500 text-lg';
            gridContainer.appendChild(message);
        }
    }
};
</script>
</body>
</html>
