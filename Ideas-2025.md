# HeartBioPortal - Google Summer of Code 2025 Ideas Page

## Welcome to HeartBioPortal! 🎉

HeartBioPortal is dedicated to creating open-source tools for biological pathway analysis and data processing. We're excited to participate in Google Summer of Code 2025 and welcome contributors who are passionate about bioinformatics and software development.

## About Our Projects

### PathwayGen
A JavaScript library for generating interactive metabolic pathway diagrams using SVG. It specializes in creating visual representations of biochemical pathways, including compounds, enzymes, and their relationships.

### Extractor
A high-performance Rust library for filtering and processing large CSV files, with support for both streaming and indexed processing modes.

## Project Ideas

### 1. Interactive Pathway Editor for PathwayGen
**Difficulty:** Medium  
**Time:** 350 hours  
**Skills Required:** JavaScript, SVG, DOM manipulation  
**Project Type:** UI/UX Development  
**Suitable for:** Advanced undergraduate or graduate students

**Description:**  
Develop a user-friendly web-based editor that allows researchers to create and modify metabolic pathways using PathwayGen. The editor should support drag-and-drop functionality, real-time preview, and export capabilities.

**Key Deliverables:**
- Implement drag-and-drop interface for pathway components
- Create tools for connecting elements with appropriate reaction arrows
- Add support for custom styling of pathway elements
- Develop export functionality to various formats (SVG, PNG, JSON)

**Potential Mentors:**
- [Mentor Name 1] - PathwayGen Core Developer
- [Mentor Name 2] - UI/UX Specialist

### 2. Pathway Layout Optimization Algorithm
**Difficulty:** Hard  
**Time:** 175 hours  
**Skills Required:** JavaScript, Graph Theory, Algorithm Design  
**Project Type:** Algorithm Development  
**Suitable for:** Graduate students or advanced developers

**Description:**  
Implement an intelligent layout algorithm for PathwayGen that automatically arranges pathway elements to minimize crossing edges and optimize space usage while maintaining biological meaning.

**Key Deliverables:**
- Develop force-directed layout algorithm specialized for metabolic pathways
- Implement constraint-based positioning system
- Create configuration options for different layout styles
- Write comprehensive documentation and examples

**Potential Mentors:**
- [Mentor Name 3] - Algorithm Specialist
- [Mentor Name 4] - PathwayGen Maintainer

### 3. CSV Streaming Pipeline Builder for Extractor
**Difficulty:** Medium  
**Time:** 175 hours  
**Skills Required:** Rust, Data Processing, Stream Programming  
**Project Type:** Backend Development  
**Suitable for:** Undergraduate or graduate students with Rust experience

**Description:**  
Create a pipeline builder interface for Extractor that allows users to define complex CSV processing workflows using a chainable API.

**Key Deliverables:**
- Design and implement a fluent API for pipeline construction
- Add support for custom transformations and filters
- Develop error handling and recovery mechanisms
- Create comprehensive documentation and examples

**Potential Mentors:**
- [Mentor Name 5] - Rust Developer
- [Mentor Name 6] - Data Processing Specialist

### 4. Memory-Efficient Index Generation for Extractor
**Difficulty:** Easy  
**Time:** 90 hours  
**Skills Required:** Rust, Data Structures  
**Project Type:** Performance Optimization  
**Suitable for:** Undergraduate students

**Description:**  
Implement a memory-efficient indexing system for Extractor that allows quick access to specific rows in large CSV files without loading the entire file into memory.

**Key Deliverables:**
- Design and implement an efficient indexing structure
- Add support for multiple index types
- Create benchmarking suite
- Write documentation and usage examples

**Potential Mentors:**
- [Bohdan Khomtchouk] - Performance Optimization Specialist
- [Mentor Name 8] - Extractor Maintainer

## Getting Started

### Communication
- **Mailing List:** [link to mailing list]
- **Slack Server:** [https://khomtchouklab.slack.com/archives/C086LFHDE9M]
- **Development Forum:** [link to forum]

### Resources
- [PathwayGen Documentation](link)
- [Extractor Documentation](link)
- [Contributing Guidelines](link)
- [Development Setup Guide](link)

### Application Process
1. Join our Slack server and introduce yourself
2. Pick a project that interests you
3. Discuss your approach with potential mentors
4. Submit your proposal using our [Application Template](link)

## Application Template
Please include the following in your application:
- Personal Information
- Project Choice and Motivation
- Technical Experience
- Proposed Timeline
- Previous Open Source Experience
- Time Commitment and Availability
- University/College Information (if applicable)

## Selection Criteria
We evaluate applications based on:
- Technical skills and experience
- Understanding of the project
- Communication abilities
- Previous contributions (if any)
- Quality of proposal

## Timeline
- February 22: Organization Applications Open
- March 19: Organization Acceptances Announced
- April 4: GSoC Contributor Application Period Begins
- May 4: Accepted GSoC Contributors Announced
- May 27: Coding Begins
- August 26: Final Evaluations Due

For any questions, please reach out to us on Slack or heartbioportal@gmail.com.

---
*Last updated: January 1, 2025*
