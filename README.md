# Cyber Topology Mission

A quick drag-and-drop check where students match clue cards to star, mesh, and bus topology diagrams.

**[▶ Play it live](https://richardtokar.github.io/topology/)** · No install, no login — runs in any modern browser.

![Screenshot of Cyber Topology Mission](.github/screenshot.png)

## What students do

- Start the mission and see an illustrated board with three topology panels: Star, Mesh, and Bus.
- Drag a clue card onto the panel it describes, or tap a card to select it and then tap a panel. Clues cover twisted-pair cabling in a star, what happens when one device fails, and redundancy and fault tolerance in a mesh.
- Get instant feedback on every placement: the panel flashes, and a short explanation says why the answer is right, or which topology the clue points to.
- Each card gets one scored try. Wrong placements count right away, and resolved cards move to a "Resolved Questions" list marked correct or incorrect.
- Finish with a final score out of 3 and a quick review of the key facts, then play again if they like.

## Learning objectives

- Students will be able to identify star, mesh, and bus topologies from a diagram.
- Students will be able to connect a star topology with twisted-pair Ethernet cabling, the kind used in a typical classroom.
- Students will be able to explain why one failed device in a star usually affects only that device.
- Students will be able to explain how a mesh topology provides redundancy and fault tolerance.

## Exam alignment

- **CompTIA Network+ (N10-009)**
  - 1.0 Networking Concepts: network topologies and the cabling commonly used with them

## Using it in class

- **Time:** 2–3 minutes per student. It works best as a short warm-up or exit ticket right after a topology lesson.
- **Discussion starter:** project it and play together. Have the class vote before each drop, then ask, "What would happen in a bus if the main cable failed?"
- **Extend it:** none of the clue cards belong on the Bus panel. Ask students to write a bus-topology clue card of their own, and to explain why it would not fit star or mesh.
- **Checking completion:** there is no completion code. Students screenshot the final score screen.

## Run it locally

The game is `index.html` plus the board image `topologies.png`. Keep them in the same folder.

```bash
git clone https://github.com/richardtokar/topology.git
cd topology
# then open index.html in any modern browser
```

## License

Released under the [MIT License](LICENSE). © 2026 Richard Tokar. Teachers: feel free to use and adapt it with your classes.

## About

Built by [Richard Tokar](https://richardtokar.us), Computer Technology teacher at OCM BOCES.
