# 🧬 BioMed Research Suite

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub Pages](https://img.shields.io/badge/demo-live-success)](https://yourusername.github.io/biomedical-research-suite/)

**Advanced Molecular Dynamics & Cellular Simulation Platform**

A comprehensive, browser-based biomedical research platform featuring molecular docking, cellular dynamics, protein folding, pathway analysis, and high-quality video simulation capabilities with real-time recording.

![Platform Preview](https://via.placeholder.com/1200x600/667eea/FFFFFF?text=BioMed+Research+Suite)

## 🌟 Features

### 🔬 Molecular Docking Simulation
- **Interactive Ligand-Protein Docking**: Simulate binding interactions with real-time visualization
- **Multiple Target Proteins**: β-Tubulin, Kinase Domain, GPCR Receptor, HIV Protease, DNA Polymerase
- **Binding Affinity Analysis**: Calculate and visualize binding energies (kcal/mol)
- **Interaction Mapping**: Hydrogen bonds, hydrophobic contacts, and electrostatic interactions
- **RMSD Calculations**: Root-mean-square deviation analysis
- **Export Capabilities**: Save docking results in JSON format

### 🦠 Cellular Dynamics
- **Live Cell Simulation**: Real-time cellular behavior modeling
- **Multiple Cell Types**: Neurons, Cardiomyocytes, Hepatocytes, Cancer Cells, Stem Cells
- **Population Dynamics**: Customizable cell populations (10-200 cells)
- **Growth Modeling**: Adjustable growth rates and division events
- **Apoptosis Tracking**: Monitor programmed cell death events
- **Time-Course Analysis**: Track cellular events over simulation time

### 🧪 Protein Folding Dynamics
- **Sequence-Based Prediction**: Enter amino acid sequences for structure prediction
- **Multiple Algorithms**: Molecular Dynamics, Monte Carlo, Rosetta, AlphaFold-inspired
- **Force Fields**: AMBER, CHARMM, GROMOS support
- **Secondary Structure Analysis**: α-helix, β-sheet, and random coil detection
- **Ramachandran Plot Generation**: Validate protein backbone geometry
- **Energy Minimization**: Configurable optimization steps (100-10,000)
- **Confidence Scoring**: Structure prediction reliability metrics

### 🔗 Cellular Pathway Analysis
- **Major Signaling Pathways**: 
  - MAPK/ERK Pathway
  - PI3K/AKT Pathway
  - Wnt Signaling
  - Notch Pathway
  - NF-κB Pathway
  - JAK/STAT Pathway
- **Network Visualization**: Interactive pathway node mapping
- **Stimulus Response**: Adjustable signal intensity (0-100%)
- **Inhibitor Modeling**: MEK, PI3K, and JAK inhibitor effects
- **Phosphorylation Tracking**: Monitor post-translational modifications
- **Feedback Loop Detection**: Identify positive and negative regulatory circuits
- **Cross-Talk Analysis**: Detect pathway interactions
- **Export Options**: SBML, BioPAX, and GraphML formats

### 🎬 Video Simulation & Recording
- **Six Simulation Types**:
  1. **Molecular Dynamics**: Multi-particle systems with real-time interactions
  2. **Membrane Transport**: Lipid bilayer with active transport visualization
  3. **Gene Transcription**: DNA-to-RNA transcription with RNA polymerase
  4. **Cell Division (Mitosis)**: Complete cell cycle visualization (Prophase → Cytokinesis)
  5. **Immune Response**: Pathogen-T cell-antibody interactions
  6. **Neuronal Signaling**: Action potential propagation and synaptic transmission

- **Professional Recording Features**:
  - Multiple quality settings (720p, 1080p, 1440p)
  - Configurable frame rates (24, 30, 60 FPS)
  - WebM/VP9 codec for high-quality output
  - Real-time recording with file size estimation
  - One-click download functionality
  - Timeline scrubbing and frame counter

- **Animation Controls**:
  - Adjustable animation speed (1-100%)
  - Play/pause/stop controls
  - Frame-by-frame navigation
  - Recording duration tracking

## 🚀 Quick Start

### Option 1: GitHub Pages Deployment (Recommended)

1. **Fork or Clone this Repository**
   ```bash
   git clone https://github.com/yourusername/biomedical-research-suite.git
   cd biomedical-research-suite
   ```

2. **Enable GitHub Pages**
   - Go to your repository Settings → Pages
   - Under "Source", select `main` branch
   - Select `/ (root)` folder
   - Click Save

3. **Access Your Platform**
   - Your site will be live at: `https://yourusername.github.io/biomedical-research-suite/`
   - Usually takes 2-3 minutes for first deployment

### Option 2: Local Development

1. **Simple HTTP Server (Python)**
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Then visit: http://localhost:8000
   ```

2. **Node.js HTTP Server**
   ```bash
   npx http-server -p 8000
   
   # Then visit: http://localhost:8000
   ```

3. **Direct File Opening**
   - Simply open `biomedical-research-suite.html` in any modern browser
   - Note: Recording features require HTTPS or localhost

## 📚 Usage Guide

### Molecular Docking

1. Enter your ligand name (e.g., "Paclitaxel", "Imatinib")
2. Select target protein from dropdown
3. Adjust binding affinity using slider (-15 to 0 kcal/mol)
4. Set simulation temperature (273-373 K)
5. Click "Run Docking Simulation"
6. View results: binding energy, H-bonds, hydrophobic contacts, RMSD
7. Export data as JSON for further analysis

### Cellular Dynamics

1. Choose cell type (Neuron, Cardiomyocyte, etc.)
2. Set simulation duration (10-1000 seconds)
3. Define cell population (10-200 cells)
4. Adjust growth rate (0-100%)
5. Click "Start Simulation"
6. Monitor: active cells, division events, apoptosis, time elapsed
7. Use pause/reset controls as needed

### Protein Folding

1. Enter amino acid sequence (single-letter code)
2. Select folding algorithm
3. Configure energy minimization steps
4. Choose force field (AMBER/CHARMM/GROMOS)
5. Click "Predict Structure"
6. Watch progress bar for completion
7. Review: secondary structure percentages, confidence score, free energy

### Pathway Analysis

1. Select cellular pathway type
2. Set stimulus intensity (0-100%)
3. Define time course (5-240 minutes)
4. Add inhibitor if desired (optional)
5. Click "Simulate Pathway"
6. Analyze: active nodes, signal strength, phosphorylation events
7. Export network data for Cytoscape

### Video Simulation

1. Choose simulation type from dropdown
2. Adjust animation speed for desired playback
3. Select video quality and frame rate
4. Click "Start Simulation" to begin animation
5. Click "Record" when ready to capture
6. "Stop Recording" when complete
7. "Download Video" to save WebM file
8. Use timeline slider for scrubbing through frames

## 🎨 Customization

### Modify Simulation Parameters

Edit the HTML file to customize:

```javascript
// Molecular docking parameters
const defaultAffinity = -8.0;
const temperatureRange = { min: 273, max: 373 };

// Cellular dynamics
const maxCellPopulation = 200;
const growthRateRange = { min: 0, max: 100 };

// Video simulation
const videoQualities = [720, 1080, 1440];
const frameRates = [24, 30, 60];
```

### Color Schemes

Modify CSS variables in the `<style>` section:

```css
:root {
    --primary: #2563eb;        /* Main theme color */
    --secondary: #10b981;      /* Accent color */
    --danger: #ef4444;         /* Alert color */
    --warning: #f59e0b;        /* Warning color */
}
```

### Add New Pathways

Extend the pathway analysis:

```javascript
const pathways = {
    your_pathway: ['Node1', 'Node2', 'Node3', ...],
};
```

## 🔬 Technical Details

### Technologies Used
- **Frontend**: Pure HTML5, CSS3, JavaScript (ES6+)
- **Canvas API**: High-performance 2D graphics rendering
- **MediaRecorder API**: Real-time video capture
- **WebM/VP9**: Industry-standard video codec
- **Responsive Design**: Mobile-friendly interface

### Browser Compatibility
- ✅ Chrome 85+ (Recommended)
- ✅ Firefox 80+
- ✅ Safari 14+
- ✅ Edge 85+

### Performance Optimization
- Hardware-accelerated canvas rendering
- RequestAnimationFrame for smooth animations
- Efficient particle system algorithms
- Optimized recording buffer management

### File Structure
```
biomedical-research-suite/
├── biomedical-research-suite.html    # Main application (standalone)
├── README.md                          # Documentation
└── LICENSE                            # MIT License
```

## 📊 Applications

### Research & Education
- **Teaching Tool**: Visualize complex biological processes for students
- **Hypothesis Testing**: Rapid prototyping of molecular interactions
- **Literature Visualization**: Recreate published research findings
- **Presentation Material**: Generate high-quality videos for conferences

### Drug Discovery
- **Virtual Screening**: Initial ligand-protein docking assessments
- **Binding Mode Analysis**: Understand drug-target interactions
- **Pathway Mapping**: Identify potential therapeutic targets
- **Mechanism Visualization**: Illustrate drug mechanisms of action

### Systems Biology
- **Network Analysis**: Study cellular pathway interactions
- **Signal Transduction**: Model information flow in cells
- **Multi-Scale Modeling**: Connect molecular to cellular levels
- **Feedback Loop Identification**: Detect regulatory circuits

## 🛠️ Development

### Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Roadmap

- [ ] 3D molecular visualization (Three.js integration)
- [ ] Advanced force field calculations
- [ ] PDB file import/export
- [ ] Integration with PubChem API
- [ ] Machine learning predictions
- [ ] Collaborative simulation features
- [ ] Cloud rendering for complex simulations
- [ ] Mobile app versions (iOS/Android)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 David Smith

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 🙏 Acknowledgments

- Inspired by modern computational biology tools
- Built for the scientific community
- Designed for educational accessibility
- Optimized for research workflows

## 📞 Contact & Support

- **Author**: David Smith
- **Email**: [your.email@example.com](mailto:your.email@example.com)
- **GitHub**: [@yourusername](https://github.com/yourusername)
- **Issues**: [Report bugs or request features](https://github.com/yourusername/biomedical-research-suite/issues)
- **Discussions**: [Join the community](https://github.com/yourusername/biomedical-research-suite/discussions)

## 🌐 Resources

### Related Tools
- [PyMOL](https://pymol.org/) - Molecular visualization
- [Cytoscape](https://cytoscape.org/) - Network analysis
- [VMD](https://www.ks.uiuc.edu/Research/vmd/) - Molecular dynamics
- [GROMACS](https://www.gromacs.org/) - MD simulations

### Learning Materials
- [Molecular Modeling Basics](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3151383/)
- [Cell Biology Animations](https://www.dnalc.org/)
- [Protein Folding Guide](https://pubs.acs.org/doi/10.1021/acs.jchemed.8b00026)
- [Signaling Pathways Database](https://www.genome.jp/kegg/pathway.html)

---

<div align="center">

**⭐ Star this repository if you find it useful!**

Made with ❤️ for the scientific community

[View Demo](https://yourusername.github.io/biomedical-research-suite/) • [Report Bug](https://github.com/yourusername/biomedical-research-suite/issues) • [Request Feature](https://github.com/yourusername/biomedical-research-suite/issues)

</div>
