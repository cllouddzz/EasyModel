# EasyModel
A modeling mobile app with an ai assistant to build models painlessley
[index.html](https://github.com/user-attachments/files/26729521/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"/>
  <title>3D Model Builder</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
  <!-- Use Import Map to resolve bare specifiers dynamically from unpkg -->
  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
        "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
      }
    }
  </script>
</head>
<body>
  <!-- 3D Canvas -->
  <div id="canvas-container"></div>

  <!-- UI Layer -->
  <div id="ui-layer">
    <!-- Header -->
    <header class="ui-element">
      <h1 class="logo">Builder 3D</h1>
      <button id="btn-export" class="btn btn-primary">Export OBJ</button>
    </header>

    <!-- Shape Toolbar (Home Screen equivalent) -->
    <div id="shape-toolbar" class="ui-element">
      <button class="shape-btn" data-shape="box">Cube</button>
      <button class="shape-btn" data-shape="sphere">Sphere</button>
      <button class="shape-btn" data-shape="cylinder">Cylinder</button>
    </div>

    <!-- Transform Toolbar (Left Editor Panel) -->
    <div id="transform-toolbar" class="ui-element">
      <button class="tool-icon-btn active" data-mode="translate" title="Move (G)">☩</button>
      <button class="tool-icon-btn" data-mode="rotate" title="Rotate (R)">↻</button>
      <button class="tool-icon-btn" data-mode="scale" title="Scale (S)">⤢</button>
    </div>

    <!-- Properties Panel (Right Editor Panel) -->
    <div id="properties-panel" class="ui-element slide-out">
      <h3 class="panel-title">Properties</h3>
      
      <!-- Transform Inputs -->
      <div class="prop-group">
        <div class="prop-label">Position</div>
        <div class="prop-row">
          <span class="prop-axis-label x">X</span><input type="number" step="0.5" id="prop-px" class="prop-input">
        </div>
        <div class="prop-row">
          <span class="prop-axis-label y">Y</span><input type="number" step="0.5" id="prop-py" class="prop-input">
        </div>
        <div class="prop-row">
          <span class="prop-axis-label z">Z</span><input type="number" step="0.5" id="prop-pz" class="prop-input">
        </div>
      </div>

      <div class="prop-group">
        <div class="prop-label">Rotation</div>
        <div class="prop-row">
          <span class="prop-axis-label x">X</span><input type="number" step="15" id="prop-rx" class="prop-input">
        </div>
        <div class="prop-row">
          <span class="prop-axis-label y">Y</span><input type="number" step="15" id="prop-ry" class="prop-input">
        </div>
        <div class="prop-row">
          <span class="prop-axis-label z">Z</span><input type="number" step="15" id="prop-rz" class="prop-input">
        </div>
      </div>

      <div class="prop-group">
        <div class="prop-label">Scale</div>
        <div class="prop-row">
          <span class="prop-axis-label x">X</span><input type="number" step="0.5" min="0.1" id="prop-sx" class="prop-input">
        </div>
        <div class="prop-row">
          <span class="prop-axis-label y">Y</span><input type="number" step="0.5" min="0.1" id="prop-sy" class="prop-input">
        </div>
        <div class="prop-row">
          <span class="prop-axis-label z">Z</span><input type="number" step="0.5" min="0.1" id="prop-sz" class="prop-input">
        </div>
      </div>

      <!-- Color Picker -->
      <div class="prop-group color-picker-wrapper">
        <input type="color" id="prop-color" value="#ffffff">
        <div class="prop-label" style="margin:0;">Color</div>
      </div>

      <button id="btn-delete" class="btn-danger">Delete Object</button>
    </div>

    <!-- Bottom Hint -->
    <div class="bottom-bar">
      Drag background to rotate camera. Scroll to zoom. Click objects to select.
    </div>
  </div>

    <!-- Export Modal -->
    <div id="export-modal" class="overlay hidden ui-element">
      <div class="modal-content">
        <h2>Export Model</h2>
        <p>Works with Blender, Unity, etc. Saved as an OBJ file.</p>
        <div class="modal-actions">
          <button id="btn-cancel-export" class="btn">Cancel</button>
          <button id="btn-confirm-export" class="btn btn-primary">Download .OBJ</button>
        </div>
      </div>
    </div>
  
    <!-- AI Assistant Panel -->
    <div id="ai-panel" class="ui-element">
      <div class="ai-header">
        ✨ AI Assistant
        <button id="btn-toggle-ai" class="btn-icon">_</button>
      </div>
      <div id="ai-chat-log" class="ai-body">
        <div class="chat-msg ai">Hello! Type things like "add a red cube" or "make it bigger".</div>
      </div>
      <div class="ai-footer">
        <input type="text" id="ai-input" placeholder="Ask AI to build..." autocomplete="off">
        <button id="btn-ai-send" class="btn-primary">Send</button>
      </div>
    </div>

  <!-- Inline Application Logic -->
  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
    import { TransformControls } from 'three/addons/controls/TransformControls.js';
    import { OBJExporter } from 'three/addons/exporters/OBJExporter.js';

    // State
    const state = {
      objects: [],
      selectedObject: null,
      isUpdatingFromUI: false
    };

    // DOM References
    const dom = {
      canvas: document.getElementById('canvas-container'),
      panel: document.getElementById('properties-panel'),
      px: document.getElementById('prop-px'), py: document.getElementById('prop-py'), pz: document.getElementById('prop-pz'),
      rx: document.getElementById('prop-rx'), ry: document.getElementById('prop-ry'), rz: document.getElementById('prop-rz'),
      sx: document.getElementById('prop-sx'), sy: document.getElementById('prop-sy'), sz: document.getElementById('prop-sz'),
      color: document.getElementById('prop-color'),
      deleteBtn: document.getElementById('btn-delete'),
      exportBtn: document.getElementById('btn-export'),
      exportModal: document.getElementById('export-modal'),
      cancelExport: document.getElementById('btn-cancel-export'),
      confirmExport: document.getElementById('btn-confirm-export'),
      shapeBtns: document.querySelectorAll('.shape-btn'),
      toolBtns: document.querySelectorAll('.tool-icon-btn'),
      aiToggle: document.getElementById('btn-toggle-ai'),
      aiPanel: document.getElementById('ai-panel'),
      aiChatLog: document.getElementById('ai-chat-log'),
      aiInput: document.getElementById('ai-input'),
      aiSend: document.getElementById('btn-ai-send')
    };

    // Init Three.js Scene
    const scene = new THREE.Scene();
    scene.background = new THREE.Color('#0f172a');
    scene.fog = new THREE.FogExp2('#0f172a', 0.015);

    // Floor Grid
    const grid = new THREE.GridHelper(50, 50, 0x334155, 0x1e293b);
    scene.add(grid);

    // Lighting
    scene.add(new THREE.AmbientLight(0xffffff, 0.6));
    const dirLight = new THREE.DirectionalLight(0xffffff, 1.2);
    dirLight.position.set(10, 20, 10);
    dirLight.castShadow = true;
    scene.add(dirLight);

    // Camera
    const camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.set(8, 6, 10);

    // Renderer
    const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    dom.canvas.appendChild(renderer.domElement);

    // Controls
    const orbit = new OrbitControls(camera, renderer.domElement);
    orbit.enableDamping = true;
    orbit.dampingFactor = 0.05;
    orbit.maxDistance = 100;

    const transformControl = new TransformControls(camera, renderer.domElement);
    scene.add(transformControl);

    transformControl.addEventListener('dragging-changed', (event) => {
      orbit.enabled = !event.value;
    });

    transformControl.addEventListener('change', () => {
      if (state.selectedObject && !state.isUpdatingFromUI) {
        updatePanelFromObject();
      }
      if (!transformControl.dragging) saveSceneToStorage();
    });

    transformControl.addEventListener('mouseUp', saveSceneToStorage);

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    // Shapes Creation
    function addShape(type, colorHex = '#3b82f6', pos, rot, scale) {
      let geometry;
      if (type === 'box') geometry = new THREE.BoxGeometry(2, 2, 2);
      else if (type === 'sphere') geometry = new THREE.SphereGeometry(1.2, 32, 16);
      else if (type === 'cylinder') geometry = new THREE.CylinderGeometry(1, 1, 2, 32);

      const material = new THREE.MeshStandardMaterial({ color: colorHex, roughness: 0.4, metalness: 0.1 });
      const mesh = new THREE.Mesh(geometry, material);
      mesh.castShadow = true;
      mesh.receiveShadow = true;
      mesh.userData = { isEditable: true, shapeType: type };
      
      if (pos) mesh.position.set(...pos);
      else mesh.position.y = 1;
      
      if (rot) mesh.rotation.set(...rot);
      if (scale) mesh.scale.set(...scale);

      scene.add(mesh);
      state.objects.push(mesh);
      selectObject(mesh);
      saveSceneToStorage();
      return mesh;
    }

    dom.shapeBtns.forEach(btn => {
      btn.addEventListener('click', () => addShape(btn.dataset.shape));
    });

    // Object Picking
    const raycaster = new THREE.Raycaster();
    const mouse = new THREE.Vector2();
    let clickStart = { x: 0, y: 0 };

    renderer.domElement.addEventListener('pointerdown', (e) => {
      clickStart = { x: e.clientX, y: e.clientY };
    });

    renderer.domElement.addEventListener('pointerup', (e) => {
      if (transformControl.dragging) return;
      if (Math.abs(e.clientX - clickStart.x) > 3 || Math.abs(e.clientY - clickStart.y) > 3) return;

      mouse.x = (e.clientX / window.innerWidth) * 2 - 1;
      mouse.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(mouse, camera);

      const intersects = raycaster.intersectObjects(state.objects);
      if (intersects.length > 0) {
        selectObject(intersects[0].object);
      } else {
        selectObject(null);
      }
    });

    function selectObject(obj) {
      state.selectedObject = obj;
      if (obj) {
        transformControl.attach(obj);
        dom.panel.classList.remove('slide-out');
        updatePanelFromObject();
      } else {
        transformControl.detach();
        dom.panel.classList.add('slide-out');
      }
    }

    // Tools Switching
    dom.toolBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        dom.toolBtns.forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        transformControl.setMode(btn.dataset.mode);
      });
    });

    // Keyboard Shortcuts
    window.addEventListener('keydown', (e) => {
      if (e.target.tagName === 'INPUT') return;
      if (e.key.toLowerCase() === 'g') { transformControl.setMode('translate'); dom.toolBtns[0].click(); }
      if (e.key.toLowerCase() === 'r') { transformControl.setMode('rotate'); dom.toolBtns[1].click(); }
      if (e.key.toLowerCase() === 's') { transformControl.setMode('scale'); dom.toolBtns[2].click(); }
      if (e.key === 'Backspace' || e.key === 'Delete') { dom.deleteBtn.click(); }
    });

    // UI Panel -> Object Map
    function updatePanelFromObject() {
      const obj = state.selectedObject;
      if (!obj) return;
      
      state.isUpdatingFromUI = true;
      dom.px.value = obj.position.x.toFixed(2);
      dom.py.value = obj.position.y.toFixed(2);
      dom.pz.value = obj.position.z.toFixed(2);

      dom.rx.value = THREE.MathUtils.radToDeg(obj.rotation.x).toFixed(1);
      dom.ry.value = THREE.MathUtils.radToDeg(obj.rotation.y).toFixed(1);
      dom.rz.value = THREE.MathUtils.radToDeg(obj.rotation.z).toFixed(1);

      dom.sx.value = obj.scale.x.toFixed(2);
      dom.sy.value = obj.scale.y.toFixed(2);
      dom.sz.value = obj.scale.z.toFixed(2);

      dom.color.value = '#' + obj.material.color.getHexString();
      state.isUpdatingFromUI = false;
    }

    function applyUIPanelToObject() {
      if (!state.selectedObject || state.isUpdatingFromUI) return;
      const obj = state.selectedObject;
      
      obj.position.set(parseFloat(dom.px.value)||0, parseFloat(dom.py.value)||0, parseFloat(dom.pz.value)||0);
      obj.rotation.set(
        THREE.MathUtils.degToRad(parseFloat(dom.rx.value)||0),
        THREE.MathUtils.degToRad(parseFloat(dom.ry.value)||0),
        THREE.MathUtils.degToRad(parseFloat(dom.rz.value)||0)
      );
      obj.scale.set(parseFloat(dom.sx.value)||0.01, parseFloat(dom.sy.value)||0.01, parseFloat(dom.sz.value)||0.01);
      
      obj.material.color.set(dom.color.value);
      saveSceneToStorage();
    }

    ['px','py','pz','rx','ry','rz','sx','sy','sz', 'color'].forEach(id => {
      dom[id].addEventListener('input', applyUIPanelToObject);
      if (id !== 'color') dom[id].addEventListener('change', applyUIPanelToObject);
    });

    // Delete Object
    dom.deleteBtn.addEventListener('click', () => {
      if (!state.selectedObject) return;
      const obj = state.selectedObject;
      scene.remove(obj);
      obj.geometry.dispose();
      obj.material.dispose();
      state.objects = state.objects.filter(o => o !== obj);
      selectObject(null);
      saveSceneToStorage();
    });

    // Export Logic
    dom.exportBtn.addEventListener('click', () => dom.exportModal.classList.remove('hidden'));
    dom.cancelExport.addEventListener('click', () => dom.exportModal.classList.add('hidden'));
    dom.confirmExport.addEventListener('click', () => {
      const exporter = new OBJExporter();
      const group = new THREE.Group();
      state.objects.forEach(obj => group.add(obj.clone()));
      const objData = exporter.parse(group);
      
      const blob = new Blob([objData], { type: 'text/plain' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'model.obj';
      a.click();
      URL.revokeObjectURL(url);
      dom.exportModal.classList.add('hidden');
    });

    // Local Storage
    function saveSceneToStorage() {
      const data = state.objects.map(obj => ({
        type: obj.userData.shapeType,
        color: '#' + obj.material.color.getHexString(),
        pos: [obj.position.x, obj.position.y, obj.position.z],
        rot: [obj.rotation.x, obj.rotation.y, obj.rotation.z],
        scale: [obj.scale.x, obj.scale.y, obj.scale.z]
      }));
      localStorage.setItem('3d_model_builder_save', JSON.stringify(data));
    }

    function loadSceneFromStorage() {
      const dataStr = localStorage.getItem('3d_model_builder_save');
      if (!dataStr) return;
      try {
        const data = JSON.parse(dataStr);
        data.forEach(item => addShape(item.type, item.color, item.pos, item.rot, item.scale));
        selectObject(null); // Ensure nothing is selected on load
      } catch (e) {
        console.error('Save format corrupted, starting fresh.', e);
      }
    }

    loadSceneFromStorage();

    // AI Assistant Logic
    let aiMinimized = false;
    dom.aiToggle.addEventListener('click', () => {
      aiMinimized = !aiMinimized;
      if(aiMinimized) {
        dom.aiPanel.classList.add('minimized');
        dom.aiToggle.innerText = '□';
      } else {
        dom.aiPanel.classList.remove('minimized');
        dom.aiToggle.innerText = '_';
      }
    });

    function addChatMsg(text, isUser = false) {
      const msg = document.createElement('div');
      msg.className = `chat-msg ${isUser ? 'user' : 'ai'}`;
      msg.innerText = text;
      dom.aiChatLog.appendChild(msg);
      dom.aiChatLog.scrollTop = dom.aiChatLog.scrollHeight;
    }

    // A smart local NLP parser mapping keywords to actions
    const COLORS = {
      red: '#ef4444', blue: '#3b82f6', green: '#10b981', yellow: '#eab308',
      purple: '#a855f7', orange: '#f97316', pink: '#ec4899', white: '#ffffff', black: '#000000'
    };

    function parseAICommand(query) {
      const q = query.toLowerCase();
      
      // 1. Adding objects
      if (q.includes('add') || q.includes('create') || q.includes('make a')) {
        let shape = 'box';
        if (q.includes('sphere')) shape = 'sphere';
        else if (q.includes('cylinder')) shape = 'cylinder';
        else if (q.includes('cube')) shape = 'box';
        
        let color = '#3b82f6';
        let foundColor = Object.keys(COLORS).find(c => q.includes(c));
        if (foundColor) color = COLORS[foundColor];

        addShape(shape, color);
        return `I added a ${foundColor || 'blue'} ${shape === 'box'?'cube':shape} for you.`;
      }

      // Ensure an object is selected for subsequent commands
      if (!state.selectedObject) {
         if(state.objects.length > 0) {
             selectObject(state.objects[state.objects.length-1]);
         } else {
             return "Please add an object first, or select one to modify.";
         }
      }

      const obj = state.selectedObject;

      // 2. Coloring
      if (q.includes('color') || q.includes('paint') || q.includes('turn') || Object.keys(COLORS).some(c => q.includes(c))) {
        let foundColor = Object.keys(COLORS).find(c => q.includes(c));
        if (foundColor) {
           obj.material.color.set(COLORS[foundColor]);
           updatePanelFromObject();
           saveSceneToStorage();
           return `Changed the color to ${foundColor}.`;
        }
      }

      // 3. Scaling
      if (q.includes('bigger') || q.includes('scale up') || q.includes('larger')) {
        obj.scale.multiplyScalar(1.5);
        updatePanelFromObject();
        saveSceneToStorage();
        return "Made it bigger.";
      }
      if (q.includes('smaller') || q.includes('scale down') || q.includes('shrink')) {
        obj.scale.multiplyScalar(0.7);
        updatePanelFromObject();
        saveSceneToStorage();
        return "Shrunk it down.";
      }

      // 4. Moving
      if (q.includes('move up')) {
        obj.position.y += 1;
        updatePanelFromObject();
        saveSceneToStorage();
        return "Moved up.";
      }
      if (q.includes('move down')) {
        obj.position.y -= 1;
        updatePanelFromObject();
        saveSceneToStorage();
        return "Moved down.";
      }
      if (q.includes('move left')) {
        obj.position.x -= 1;
        updatePanelFromObject();
        saveSceneToStorage();
        return "Moved left.";
      }
      if (q.includes('move right')) {
        obj.position.x += 1;
        updatePanelFromObject();
        saveSceneToStorage();
        return "Moved right.";
      }

      // 5. Deleting
      if (q.includes('delete') || q.includes('remove') || q.includes('destroy')) {
         dom.deleteBtn.click();
         return "Poof! It's gone.";
      }

      return "I didn't quite catch that. Try 'add a red sphere' or 'make it bigger'.";
    }

    function processAI() {
      const query = dom.aiInput.value.trim();
      if (!query) return;
      addChatMsg(query, true);
      dom.aiInput.value = '';
      
      // Simulate slight processing delay
      setTimeout(() => {
        const response = parseAICommand(query);
        addChatMsg(response, false);
      }, 400);
    }

    dom.aiSend.addEventListener('click', processAI);
    dom.aiInput.addEventListener('keydown', (e) => {
       if (e.key === 'Enter') processAI();
    });

    // Render loop
    function animate() {
      requestAnimationFrame(animate);
      orbit.update();
      renderer.render(scene, camera);
    }
    animate();
  </script>
</body>
</html>
[style.css](https://github.com/user-attachments/files/26729539/style.css)
:root {
  --bg-dark: #0f172a;
  --bg-panel: rgba(30, 41, 59, 0.85);
  --text-light: #e5e7eb;
  --text-dim: #94a3b8;
  --accent-blue: #3b82f6;
  --accent-blue-hover: #2563eb;
  --border-color: #334155;
  --border-light: rgba(255,255,255,0.1);
}

* { 
  box-sizing: border-box; 
  margin: 0; 
  padding: 0; 
}

body {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  background-color: var(--bg-dark);
  color: var(--text-light);
  overflow: hidden;
  width: 100vw;
  height: 100vh;
  -webkit-font-smoothing: antialiased;
}

/* Canvas layer */
#canvas-container {
  position: absolute;
  top: 0; 
  left: 0;
  width: 100vw; 
  height: 100vh;
  z-index: 1;
}

/* UI abstraction allowing pointer passthrough to canvas */
#ui-layer {
  position: absolute;
  inset: 0;
  z-index: 10;
  pointer-events: none;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.ui-element {
  pointer-events: auto;
}

.hidden { 
  display: none !important; 
}

/* Top Header */
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.25rem 1.5rem;
  background: linear-gradient(180deg, rgba(15,23,42,0.9) 0%, transparent 100%);
  border-bottom: 1px solid transparent;
}

h1.logo {
  font-size: 1.25rem;
  font-weight: 700;
  letter-spacing: -0.03em;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
h1.logo::before {
  content: "";
  display: inline-block;
  width: 1.25rem; height: 1.25rem;
  background: var(--accent-blue);
  border-radius: 4px;
}

/* Buttons */
.btn {
  background: var(--bg-panel);
  border: 1px solid var(--border-light);
  color: var(--text-light);
  padding: 0.5rem 1rem;
  border-radius: 0.5rem;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
  backdrop-filter: blur(10px);
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
}
.btn:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: var(--text-dim);
}
.btn-primary {
  background: var(--accent-blue);
  border-color: var(--accent-blue);
  color: white;
}
.btn-primary:hover {
  background: var(--accent-blue-hover);
  transform: translateY(-1px);
}
.btn-danger {
  width: 100%;
  background: rgba(239, 68, 68, 0.1);
  border: 1px solid rgba(239, 68, 68, 0.4);
  color: #f87171;
  padding: 0.75rem;
  border-radius: 0.5rem;
  font-weight: 600;
  transition: 0.2s;
  margin-top: 1rem;
}
.btn-danger:hover {
  background: rgba(239, 68, 68, 0.2);
  border-color: #ef4444;
}

/* Shape Toolbar */
#shape-toolbar {
  display: flex;
  gap: 0.75rem;
  justify-content: center;
  width: fit-content;
  margin: 0 auto;
  padding: 0.5rem;
  background: var(--bg-panel);
  backdrop-filter: blur(12px);
  border: 1px solid var(--border-light);
  border-radius: 2rem;
  box-shadow: 0 4px 20px rgba(0,0,0,0.3);
  margin-top: 1rem;
}
.shape-btn {
  background: transparent;
  border: none;
  color: var(--text-light);
  font-weight: 500;
  font-size: 0.875rem;
  padding: 0.5rem 1.25rem;
  border-radius: 1.5rem;
  cursor: pointer;
  transition: background 0.2s;
}
.shape-btn:hover {
  background: rgba(255,255,255,0.1);
}

/* Left Transformer Tools */
#transform-toolbar {
  position: absolute;
  left: 1.5rem;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
.tool-icon-btn {
  width: 2.75rem; height: 2.75rem;
  border-radius: 0.75rem;
  background: var(--bg-panel);
  backdrop-filter: blur(8px);
  border: 1px solid var(--border-light);
  color: var(--text-dim);
  display: flex; justify-content: center; align-items: center;
  cursor: pointer; transition: all 0.2s;
  font-size: 0.875rem;
  font-weight: 600;
}
.tool-icon-btn:hover { 
  color: var(--text-light); 
  background: rgba(255,255,255,0.15); 
}
.tool-icon-btn.active { 
  background: var(--accent-blue); 
  border-color: var(--accent-blue);
  color: white;
  box-shadow: 0 0 15px rgba(59, 130, 246, 0.4);
}

/* Right Properties Panel */
#properties-panel {
  position: absolute;
  right: 1.5rem;
  top: 6rem;
  width: 260px;
  background: var(--bg-panel);
  backdrop-filter: blur(16px);
  border: 1px solid var(--border-light);
  border-radius: 1rem;
  padding: 1.25rem;
  transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.3s ease;
  box-shadow: 0 10px 30px rgba(0,0,0,0.5);
  max-height: calc(100vh - 8rem);
  overflow-y: auto;
}
#properties-panel.slide-out { 
  transform: translateX(120%); 
  opacity: 0;
  pointer-events: none;
}

.panel-title { 
  font-size: 0.75rem; 
  color: var(--text-dim); 
  text-transform: uppercase; 
  letter-spacing: 0.05em; 
  font-weight: 600; 
  margin-bottom: 1rem; 
  border-bottom: 1px solid rgba(255,255,255,0.05);
  padding-bottom: 0.5rem;
}
.prop-group { margin-bottom: 1.25rem; }
.prop-label { font-size: 0.75rem; color: var(--text-dim); margin-bottom: 0.25rem; }

.prop-row { 
  display: flex; 
  align-items: center; 
  gap: 0.5rem; 
  margin-bottom: 0.5rem; 
}
.prop-axis-label { 
  font-size: 0.75rem; 
  color: var(--text-light); 
  background: rgba(0,0,0,0.2); 
  width: 1.5rem; height: 1.5rem; 
  display: flex; justify-content: center; align-items: center; 
  border-radius: 0.25rem;
  font-weight: bold;
}
.prop-axis-label.x { color: #f87171; }
.prop-axis-label.y { color: #4ade80; }
.prop-axis-label.z { color: #60a5fa; }

.prop-input { 
  flex-grow: 1;
  background: rgba(15,23,42,0.8); 
  border: 1px solid var(--border-color); 
  color: white; 
  padding: 0.4rem; 
  border-radius: 0.25rem; 
  font-family: monospace;
  font-size: 0.8125rem;
  width: 100%;
}
.prop-input:focus {
  outline: none;
  border-color: var(--accent-blue);
}

.color-picker-wrapper {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  background: rgba(15,23,42,0.6);
  padding: 0.5rem;
  border-radius: 0.5rem;
  border: 1px solid var(--border-color);
}
#prop-color { 
  width: 2rem; height: 2rem; 
  border: none; border-radius: 50%; 
  background: none; cursor: pointer; 
  padding: 0;
  overflow: hidden;
}
#prop-color::-webkit-color-swatch-wrapper { padding: 0; }
#prop-color::-webkit-color-swatch { border: none; border-radius: 50%; }

/* Bottom Hint Bar */
.bottom-bar {
  text-align: center;
  padding: 1rem;
  color: var(--text-dim);
  font-size: 0.8125rem;
  background: linear-gradient(0deg, rgba(15,23,42,0.9) 0%, transparent 100%);
  margin-top: auto;
}

/* Modals */
.overlay {
  position: fixed; inset: 0; z-index: 100;
  background: rgba(15,23,42,0.85);
  backdrop-filter: blur(8px);
  display: flex; justify-content: center; align-items: center;  
}
.modal-content {
  background: var(--bg-panel);
  border: 1px solid var(--border-light);
  padding: 2.5rem; 
  border-radius: 1rem;
  text-align: center; 
  max-width: 360px; width: 90%;
  box-shadow: 0 20px 40px rgba(0,0,0,0.5);
  animation: modal-in 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}
@keyframes modal-in {
  from { transform: scale(0.95) translateY(10px); opacity: 0; }
  to { transform: scale(1) translateY(0); opacity: 1; }
}
.modal-content h2 { margin-bottom: 0.75rem; font-size: 1.25rem; color: white;}
.modal-content p { color: var(--text-dim); margin-bottom: 2rem; font-size: 0.875rem; line-height: 1.5; }
.modal-actions { display: flex; gap: 1rem; justify-content: stretch; }
.modal-actions button { flex: 1; justify-content: center;}

/* AI Assistant Panel */
#ai-panel {
  position: absolute;
  left: 5.5rem;
  bottom: 4rem;
  width: 320px;
  background: var(--bg-panel);
  backdrop-filter: blur(16px);
  border: 1px solid var(--border-light);
  border-radius: 1rem;
  display: flex;
  flex-direction: column;
  box-shadow: 0 10px 30px rgba(0,0,0,0.5);
  overflow: hidden;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  max-height: 400px;
}
#ai-panel.minimized {
  max-height: 3.5rem;
  width: 200px;
}

.ai-header {
  padding: 1rem;
  font-weight: 600;
  font-size: 0.875rem;
  background: rgba(15,23,42,0.9);
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: white;
}
.btn-icon {
  background: none;
  border: none;
  color: var(--text-dim);
  cursor: pointer;
  font-size: 1rem;
  line-height: 1;
}
.btn-icon:hover { color: white; }

.ai-body {
  flex-grow: 1;
  padding: 1rem;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  min-height: 200px;
}
.chat-msg {
  padding: 0.6rem 0.85rem;
  border-radius: 1rem;
  font-size: 0.8125rem;
  line-height: 1.4;
  max-width: 85%;
  word-wrap: break-word;
}
.chat-msg.ui {
  background: var(--bg-dark);
  color: var(--text-dim);
  align-self: center;
  font-style: italic;
  font-size: 0.75rem;
}
.chat-msg.ai {
  background: rgba(59, 130, 246, 0.15);
  border: 1px solid rgba(59, 130, 246, 0.3);
  color: #eff6ff;
  align-self: flex-start;
  border-bottom-left-radius: 0.25rem;
}
.chat-msg.user {
  background: #334155;
  color: white;
  align-self: flex-end;
  border-bottom-right-radius: 0.25rem;
}

.ai-footer {
  padding: 0.75rem;
  background: rgba(15,23,42,0.95);
  border-top: 1px solid var(--border-color);
  display: flex;
  gap: 0.5rem;
}
#ai-input {
  flex-grow: 1;
  background: var(--bg-dark);
  border: 1px solid var(--border-color);
  color: white;
  padding: 0.5rem 0.75rem;
  border-radius: 1rem;
  font-size: 0.8125rem;
  outline: none;
}
#ai-input:focus { border-color: var(--accent-blue); }
#btn-ai-send {
  padding: 0.5rem 0.85rem;
  border-radius: 1rem;
  font-size: 0.8125rem;
}

/* Responsive */
@media (max-width: 768px) {
  #properties-panel { 
    right: 0; bottom: 0; top: auto; width: 100%; 
    border-radius: 1.25rem 1.25rem 0 0; 
    border-left: none; border-right: none; border-bottom: none;
    padding-bottom: 2rem;
  }
  #transform-toolbar {
    left: 1rem;
  }
  .modal-content { padding: 1.5rem; }
}
