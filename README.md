# Karthikeyan A S · Selected projects

## TrendWise AI

I built a retrieval-augmented generation (RAG) pipeline to put social posts in context. DistilBERT predicts the topic and sentiment, and spaCy identifies people and organizations to guide the search.

The pipeline combines news and Reddit search results with historical passages retrieved from ChromaDB. A cross-encoder ranks each passage against the original post. Gemini receives the five strongest matches, or fewer when less evidence is available. I return those passages alongside the summary so readers can check what informed it.

[GitHub](https://github.com/Karthikeyan-A-S/trendwise-ai) · [Read the retrieval and ranking code](https://github.com/Karthikeyan-A-S/trendwise-ai/blob/main/backend/python-backend/app.py#L140-L175)

## CircuitIQ and Smart Learning

**CircuitIQ** started with a question. Could a student sketch a logic circuit and check what it does? I used YOLO to detect gates and traced the wires between them to reconstruct the circuit. Students can compare their sketch with a clean schematic, Boolean equations and a truth table.

[CircuitIQ on GitHub](https://github.com/Karthikeyan-A-S/combinational-circuit-detector)

**Smart Learning** takes that idea into the classroom. Teachers upload an electronics lab manual. The system extracts diagrams, reads component labels with OCR and traces connections to produce a circuit description. It flags uncertain results for review. Teachers can edit AI-generated lessons before publishing them, and students can experiment with a copy of the circuit.

[Frontend and classroom screenshots](https://github.com/Karthikeyan-A-S/smart_learning_frontend#inside-the-classroom) · [Backend and diagram recognition](https://github.com/Karthikeyan-A-S/smart_learning_backend#how-a-diagram-becomes-a-circuit)

**From paper to an interactive lesson.** The first image shows the app’s built-in walkthrough identifying components in a diode circuit. The second shows a sample student lesson on charging a capacitor.

| Component detection walkthrough | Student lesson |
| --- | --- |
| ![Component detection and orientation in the Smart Learning walkthrough](https://raw.githubusercontent.com/Karthikeyan-A-S/smart_learning_backend/main/docs/screenshots/detect.png) | ![Student view of a sample capacitor experiment](https://raw.githubusercontent.com/Karthikeyan-A-S/smart_learning_frontend/main/docs/screenshots/student.png) |

**Try the experiment in [Fluxbench](https://karthikeyan-a-s.github.io/fluxbench/).** The screenshot below shows the simulator inside Smart Learning. In the standalone demo, change the resistance from 1 to 2 kΩ and press Enter. Watch the capacitor charge more slowly, then open **Calculations** to see why.

[![Smart Learning workbench with the RC circuit and charging curve](https://raw.githubusercontent.com/Karthikeyan-A-S/smart_learning_frontend/main/docs/screenshots/simulation.png)](https://karthikeyan-a-s.github.io/fluxbench/)

[Simulator source](https://github.com/Karthikeyan-A-S/fluxbench)

## Mandala Graph Analyzer

I built a visual way to explore graph algorithms. Each motif in a mandala becomes a node. Change the connections between rings and compare the centrality heatmaps. A node with many neighbors can play a very different role from one that connects distant parts of the graph.

[GitHub](https://github.com/Karthikeyan-A-S/mandala-graph-analyzer) · [Explore the graph](https://karthikeyan-a-s.github.io/mandala-graph-analyzer/)

## MatCalc

MatCalc is one of my favorites because of a small feature that saves students time. I added **named matrix variables** so students can enter two matrices once, save them as `A` and `B`, and reuse them throughout a problem. With two square matrices of the same size, they can compare `A * B` with `B * A` without retyping a single entry.

[GitHub](https://github.com/Karthikeyan-A-S/MATCALC) · [Try MatCalc](https://karthikeyan-a-s.github.io/MATCALC/)

## SmartIQ

I connected an ESP32 to a React dashboard using Node.js and WebSockets. Users can monitor soil moisture, control a pump remotely or let sensor readings and weather forecasts guide irrigation. Live readings require a paired device.

[Frontend](https://github.com/Karthikeyan-A-S/SmartIQ) · [Backend](https://github.com/Karthikeyan-A-S/smartIQ_backend) · [Dashboard](https://karthikeyan-a-s.github.io/SmartIQ/)
