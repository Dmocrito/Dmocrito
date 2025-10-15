# Hi there! 👋

`> Fellow Human here \(^‿o )`

I am a computer scientist specializing in **Machine Learning** and **Signal Processing**, with a physics background that brings a unique analytical perspective to complex problems.

What drives me is the understanding that raw data alone holds little value without expert interpretation. Real value comes from human understanding. I am passionate about developing algorithms that transform data into meaningful insights.

---

### What I Do

**Algorithm Development**  
Creating optimization algorithms and statistical models for Signal Processing and ML applications

**Research Areas**  
 Multiscale data analysis • Matrix Factorization • Dictionary Learning • fMRI data analysis • Functional connectivity

**Data Science**  
Statistical analysis • Data visualization • Building interpretable ML solutions

-----


### My Tech Stack

```python
skills = {
    'languages': ['Python', 'MATLAB', 'C++', 'R'],
    'ml_frameworks': ['Scikit-learn'],
    'data_viz': ['Matplotlib', 'Seaborn', 'Plotly'],
    'tools': ['Git', 'Linux/Unix', 'Bash', 'Obsidian'],
    'legacy': ['Excel', 'Fortran'],
    'specialties': ['Signal Processing', 'Statistical Analysis', 'Algorithm Design', 'Mathematical Optimization']
}
```

### Background
🔬 **Postdoctoral Research** - ML and signal processing with peer-reviewed publications

🎓 **PhD in Computer Science** - Dictionary Learning for fMRI data analysis

🎓 **MSc in Physics** - Nanotechnology specialization


-----

### 🎯 Featured Algorithm: Fast Weighted L1-Norm Optimization
`> Of all the algorithms I have implemented, this one is my favorite ദ്ദി(˃ ᵕ ˂ )`

During my PhD research, I developed an efficient algorithm for weighted L1-norm optimization that became a critical component of a larger computational framework. While it was a small piece of the overall project, I'm particularly proud of how elegant and efficient the solution turned out to be.

#### The Challenge

Standard approaches to weighted L1-norm problems typically rely on full sorting operations, which become computationally expensive for large-scale optimization problems where this calculation needs to be performed repeatedly.

#### The Insight

The breakthrough came from combining ideas from theoretical work on weighted L1-norm with the partitioning strategy from quicksort. I realized that for certain threshold values, you don't actually need fully sorted elements - you only need to partition them around a pivot value. This observation eliminated unnecessary sorting work while still achieving the correct result.

#### The Implementation

- **Language**: C++ for maximum performance
- **Key technique**: QuickSelect-inspired partitioning instead of full sorting
- **Memory optimization**: In-place operations using pointers, critical for the memory-constrained larger system
- **Result**: Dramatic reduction in computational time compared to traditional sorting-based approaches

#### Why It Matters

This algorithm demonstrates how theoretical insights can translate into practical performance gains. By questioning whether full sorting was truly necessary and finding the minimal operation that would suffice, the solution became both more elegant and significantly faster - exactly what was needed in a computationally intensive optimization pipeline.
