![](https://github.com/figlax/CuboctSTL/blob/master/images/hybrid_structure_example.png)

This example explores the use of the hybrid_codedstructure function. It allows the creation of a hybrid lattice structure, constructed from an arbitrary number of voxel types, each with uniquely definable capping procedures (capping in this context means closing the open ends of edge voxels so that a water-tight, closed stl geometry is produced). 

There are 4 general steps to using this code: 

1. Generate the template for your structure

2. Generate the geometries for each voxel type in your structure

3. Generate the capping geometries and rules for each voxel type

4. Generating the final structure stl (using hybrid_codedstructure(template, pitch, voxel_meshes, voxel_cap_geos, closed=True)) 


### The Template
This function, as well as others in CuboctSTL, rely on a template to encode a lattice structure in space. **A template is a three-dimensional numpy array with integer codes for locations of voxels**. An entry of a 0 indicates no voxel placement, and integers starting at 1 indicate placement of different voxels types at an indicated x, y, and z location in rasterized 3d space.  
>Tip: The template must contain integer values, and the voxels must be coded starting at 1 (for example, if you have two different types of voxels, they must be coded "1" and "2" respectively in the template. They cannot be coded "2" and "3" or other values because of how the current connectivity checking code operates). It must be a numpy array.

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
>Tip: All voxels need to have the same pitch. Additionally, it is prudent to ensure that all voxels can interface with each other, else the generated stl will be open and not suitable for 3D printing.

CuboctSTL can generate cuboct voxels with a given strut_width, chamfer_factor, and pitch. hybrid_voxel() can generate a cuboct voxel with a reduced strut width that can interface with a cuboct voxel with a given maximum strut width. half_voxel() can generate the mesh geometry of a half-voxel (that includes the complete mid-plane struts and nodes). In this example, we will use all three. Note that each is generating a numpy-stl mesh object. 

    pitch = 30
    strut_width = 2
    chamfer_factor = 2.75

    one_voxel = voxel(strut_width, chamfer_factor, pitch)
    two_voxel = hybrid_voxel(strut_width*0.5, chamfer_factor, pitch, strut_width)
    three_voxel = half_voxel(strut_width, chamfer_factor, pitch)

### Capping
Closing the hybrid lattice geometry is likely the most complicated process of generating the hybrid lattice structure stl. The code must detect what voxels are on the 'edge' or 'surface' of the lattice structure and then apply the appropriate mesh to close the geometry. This is complicated by the fact that the 'capping' procedure may be different for each voxel type (for instance, the half-voxel geometry is already 'closed' on its top face. Thus, even if it is on the top edge of the structure, a 'cap' mesh should not be applied). Additionally, each voxel may have a different 'cap' geometry.
 
**Because of this, hybrid_codedstructure() allows for the explicit definition of capping procedures for each voxel type in a hybrid structure. **

The parameter that controls the capping is voxel_cap_goes. There are two ways to use it: 

1. If all voxels have the same cap geometry, and that cap geometry applies to all sides of the voxel (top, bottom, left, right, front, back), then only a single mesh object needs to be entered. 
2.  If the voxels don't have the same cap geometry, you must enter a list of cap geometries. If a voxel has different cap geometries for different sides, enter a (sub) list of the mesh geometry for each side the voxel of the form [top_cap, bottom_cap, right_cap, left_cap, back_cap, front_cap]. An entry of 0 in this list will result in no capping geometry being applied to that side of that type of voxel. 
 

> Tip: If entering only one geometry, always enter the mesh object geometry for the BOTTOM cap.

> Tip: If entering only one geometry, always enter the mesh object geometry for the BOTTOM cap.

> Tip: Be aware that the code will ONLY cap a voxel side if it detects that no other voxel is adjacent. This could potentially create problems if you have a closed-voxel geometry on the interior of a structure, next to another voxel that would normally need capping (if it were on an edge). 

Example code: 
    # Make a cuboct cap (bottom cap) 
    capmesh = cap_cuboct(strut_width, chamfer_factor)

    # make all side caps that we will use in defining capping for half-voxel
    cap_geo_top = mesh.Mesh(capmesh.data.copy())
    cap_geo_top.rotate([1, 0, 0], math.radians(180))  # rotate so normal vectors correct
    cap_geo_bottom = mesh.Mesh(capmesh.data.copy())
    cap_geo_right = mesh.Mesh(capmesh.data.copy())
    cap_geo_right.rotate([0, 1, 0], math.radians(90))
    cap_geo_left = mesh.Mesh(capmesh.data.copy())
    cap_geo_left.rotate([0, 1, 0], math.radians(270))
    cap_geo_back = mesh.Mesh(capmesh.data.copy())
    cap_geo_back.rotate([1, 0, 0], math.radians(270))
    cap_geo_front = mesh.Mesh(capmesh.data.copy())
    cap_geo_front.rotate([1, 0, 0], math.radians(90))

    # this definition of capping procedure will not cap the top of the voxel 
    default_caps = [0, cap_geo_bottom, cap_geo_right, cap_geo_left, cap_geo_back, cap_geo_front]

### Generating the Final STL
Finally, we can now run the hybrid_codedstructure() function to generate the mesh of our hybrid structure.

       hybrid_structure = hybrid_codedstructure(template, pitch, [one_voxel, two_voxel, three_voxel],
           [capmesh, capmesh, default_caps])
       hybrid_structure.save('hybrid_structure_test.stl')
       preview_mesh(hybrid_structure)
   
Notice that the order of the voxel types and their capping geometries must agree. Preview will allow you to view your structure, and the save function will save the stl in the current directory. 

### Full Example Code

    pitch = 30
    strut_width = 2
    chamfer_factor = 2.75

    template = create_test_template()

    one_voxel = voxel(strut_width, chamfer_factor, pitch)
    two_voxel = hybrid_voxel(strut_width*0.5, chamfer_factor, pitch, strut_width)
    three_voxel = half_voxel(strut_width, chamfer_factor, pitch)

    capmesh = cap_cuboct(strut_width, chamfer_factor)

    # make the default capping geometry
    cap_geo_top = mesh.Mesh(capmesh.data.copy())
    cap_geo_top.rotate([1, 0, 0], math.radians(180))  # rotate so normal vectors correct
    cap_geo_bottom = mesh.Mesh(capmesh.data.copy())
    cap_geo_right = mesh.Mesh(capmesh.data.copy())
    cap_geo_right.rotate([0, 1, 0], math.radians(90))
    cap_geo_left = mesh.Mesh(capmesh.data.copy())
    cap_geo_left.rotate([0, 1, 0], math.radians(270))
    cap_geo_back = mesh.Mesh(capmesh.data.copy())
    cap_geo_back.rotate([1, 0, 0], math.radians(270))
    cap_geo_front = mesh.Mesh(capmesh.data.copy())
    cap_geo_front.rotate([1, 0, 0], math.radians(90))

    default_caps = [0, cap_geo_bottom, cap_geo_right, cap_geo_left, cap_geo_back, cap_geo_front]

    hybrid_structure = hybrid_codedstructure(template, pitch, [one_voxel, two_voxel, three_voxel],
        [capmesh, capmesh, default_caps])
    hybrid_structure.save('hybrid_structure_test.stl')
    preview_mesh(hybrid_structure)





