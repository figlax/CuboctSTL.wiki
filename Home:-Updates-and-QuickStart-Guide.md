Welcome to the CuboctSTL wiki!

This code allows the generation of stl files for cuboct geometry using Python. It is based on the numpy-stl package. http://numpy-stl.readthedocs.io/en/latest/

Please see the QuickStart guide. Additional documentation to come. 

---
#QuickStart Guide
![](https://github.com/figlax/CuboctSTL/blob/master/images/cuboct.png)
The following guide describes how to quickly get started with the CuboctSTL code. It assumes that you are able to download and run the latest CuboctSTL code. The additional packages you will need are numpystl, matplotlib, mpl_toolkits, numpy, and math. 

This code utilizes the numpySTL mesh object data structure. http://numpy-stl.readthedocs.io/en/latest/

The code allows you to generate stl meshes for cuboct lattices. Most functions generate closed geometries by default, but usually have the capability to generate open geometry (uncapped) for purposes of modification afterwards. The main variables involved are the strut width, lattice pitch, and the node chamfer factor. The chamfer factor parameterizes the amount of reinforcement added to the node (on top of the minimum node geometry). The larger the factor, the less reinforcement. The exact definition of this parameter will be fully explained in further documentation. A typical value for the chamfer factor is 3. 

## The main functions: 

**make_lattice** creates a rectangular prism of cuboct. 

**lattice_codedstructure** creates a cuboct structure based on a given template. The template is a three-dimensional numpy array where the first dimension represents x, the second y, and the third z in three-dimensional space. At a given x, y, z location (or array entry), the entry of a 1 represents a voxel placement, a 0 represents no voxel. 

**hybrid_codedstructure** creates a cuboct structure based on a given template, with the ability to include an arbitrary number of different types of voxels. The template is a three-dimensional numpy array where the first dimension represents x, the second y, and the third z in three-dimensional space. At a given x, y, z location (or array entry), the entry of a  a 0 represents no voxel, while the entry of an integer from 1 to the number of different types of voxels will encode the placement of a given voxel type. This function also allows for specification of capping procedures and geometries for each voxel type. 

**voxel** creates a single open cuboct voxel with a given strut width, chamfer factor, and pitch.

**closed_voxel** creates a single closed cuboct voxel with a given strut width, chamfer factor, and pitch.

**hybrid_voxel** creates the voxel geometry of a reduced strength voxel whose nodes will interface with a voxel of a different given strut width (larger strut width). Specify the strut width, then specify the strut width of the largest voxel strut width it will need to interface with. Input the same pitch. This function is usually used with **hybrid_codedstructure**. 

 




## Example: 

    from CuboctSTL_v0 import *
    
    def main():
        pitch = 30
        strut_width = 2
        chamfer_factor = 2.75
        x=3
        y=3
        z=3

        lattice = make_lattice(strut_width, chamfer_factor, pitch, x, y, z)
        lattice.save('test_lattice.stl')

        template = create_test_template()
        capmesh = cap_cuboct(strut_width, chamfer_factor)
        one_voxel = voxel(strut_width, chamfer_factor, pitch)
        structure = lattice_codedstructure(one_voxel, capmesh, pitch, template)
        structure.save('coded_structure_test.stl')

        preview_mesh(lattice) #This renders a 3D plot of the geometry