#Hybrid Coded Structures: Example

This example explores the use of the hybrid_codedstructure function. It allows the creation of a hybrid lattice structure, constructed from an arbitrary number of voxel types, each with uniquely definable capping procedures (capping in this context means closing the open ends of edge voxels so that a water-tight, closed stl geometry is produced). 

There are 4 general steps to using this code: 
1. Generate the template for your structure

2. Generate the geometries for each voxel type in your structure

3. Generate the capping geometries and rules for each voxel type

4. Generating the final structure stl (using hybrid_codedstructure(...)) 


### The Template
This function, as well as others in CuboctSTL, rely on a template to encode a lattice structure in space. **A template is a three-dimensional numpy array with integer codes for locations of voxels**. An entry of a 0 indicates no voxel placement, and integers starting at 1 indicate placement of different voxels types at an indicated x, y, and z location in rasterized 3d space.  
>Tip: The template must contain integer values, and the voxels must be coded starting at 1 (for example, if you have two different types of voxels, they must be coded "1" and "2" respectively in the template. They cannot be coded "2" and "3" or other values because of how the current connectivity checking code operates). It must be a numpy array.<

You will need to create your own function to generate the template for your structure. Below is an example:
 
    def create_test_template():
        template = np.zeros((3, 3, 3), dtype=np.int)
        template[1, 1, 1] = 2
        template[1, 0, 1] = 1
        template[0, 1, 1] = 3
        template[1, 0, 0] = 1
        template[2, 1, 1] = 1
        template[2, 2, 1] = 1

        return template

In the main code: 
   template = create_test_template()


### Generating Voxel Types
You will need to generate the different types of open voxel geometry meshes that you will use in your structure.
>Tip: All voxels need to have the same pitch. Additionally, it is prudent to ensure that all voxels can interface with each other, else the generated stl will be open and not suitable for 3D printing.<

CuboctSTL can generate cuboct voxels with a given strut_width, chamfer_factor, and pitch. hybrid_voxel() can generate a cuboct voxel with a reduced strut width that can interface with a cuboct voxel with a given maximum strut width. half_voxel() can generate the mesh geometry of a half-voxel (that includes the complete mid-plane struts and nodes). In this example, we will use all three. Note that each is generating a numpy-stl mesh object. 

    pitch = 30
    strut_width = 2
    chamfer_factor = 2.75

    one_voxel = voxel(strut_width, chamfer_factor, pitch)
    two_voxel = hybrid_voxel(strut_width*0.5, chamfer_factor, pitch, strut_width)
    three_voxel = half_voxel(strut_width, chamfer_factor, pitch)

### Capping




