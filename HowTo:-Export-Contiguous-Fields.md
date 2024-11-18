# Motivation 

With the Operetta, we can deifne an arbitrary series of fields per well. We have had the situation where users would produce a series of field clusters that overlap with each other.

This page shows how we can export each cluster of fields that are touching each other as a single stitched unit

# Calling the Operetta importer from a Groovy script

We start by initialising an OperettaManager object we can work with in Fiji using Groovy
```groovy
#@ File id (label="Folder containing Operetta Index file", style="Directory")
#@ File save_directory (label="Save directory", style="Directory")
#@ Integer downsample (label="Downsample factor")

def opm = new OperettaManager.Builder().setId( id )
        .setDownsample( downsample ) // Downsample the data as requested
        .useAveraging(true) // If there is downsampling, use averaging. This makes a much less noisy image but may be slower
        .useStitcher( true ) // Use Grid/Collection Stitching to stitch and fuse the fields for each well
        .setSaveFolder(save_directory)
        .build()

def wells = opm.getWells();

// Debug options, limit the range while testing the export. Uncomment to use

// Process only two wells
// wells = wells.take(2)

// Limit the range, use only the first channel and the first 3 timepoints
//opm.getRange().updateCRange("1")
//opm.getRange().updateTRange("1:3")

// Check what we have
println opm

import ch.epfl.biop.operetta.OperettaManager
```

## Finding overlapping fields

### Making rois to have all the field coordinates

We need a way to check for each field if it overlaps with another field, and if so, add it to a new cluster. We then need to grow the clusters until we have all fields. For this we first need to compute the coordinates of each field.

```groovy
// This will allow us to slightly enlarge the Rois in the case that 
// the dataset we are working with has fields with very little to no overlap
def overlapRatio = 0.1
wells.each { well ->
    // all the fields that are inside this well
    def fields = opm.getFields( well )
   
    // We need the top left coordinate, as this will be the (0,0) for this dataset
    def topLeft = opm.getUtilities().getTopLeftCoordinates( fields )

    // Pick up an ImageJ Rectangle Roi that defines each field and its position in the well
    def rois = fields.withIndex().collect{ field, idx ->
        def fieldID = field.getIndex().getValue()
        def (sX, sY, sZ, sC, sT, sXOut, sYOut, sZOut, sCOut, sTOut) = opm.getUtilities().getIODimensions()
        def origin = opm.getUtilities().getFieldAdjustedCoordinates(field, null, null, topLeft)

        def x = origin.getLongPosition(0)
        def y = origin.getLongPosition(1)
        def w = sXOut
        def h = sYOut

        def extraW = w * overlapRatio
        def extraH = h * overlapRatio
        x -= extraW/2
        y -= extraH/2
        w += extraW
        h += extraH
        def roi = new ij.gui.Roi( x, y, w, h )
        
        // Return a map with each field, an ID and the Roi we created
        return [id:idx, field:field, roi:roi]
    }
```

### Cluster the Rois

We can create a method that will use flood filling to create clusters the algorithm is described in [ref]
```groovy
    // Define candidates that are available
    def candidates = rois.collect()

    // Define a list that will contain the discovered clusters
    def clusters = []

    // While there are available candidates
    while (!candidates.isEmpty() ) {
        // Take the last candidate as seed.
        seed = candidates.pop()

        // Prepare a queue which will contain all the fields to explore
        def Q = [] as Queue
        // Initialize this queue with the seed point
        Q.offer(seed)

        // Initialize this cluster, which contains the seed. This will contain the final list of fields that are part of this cluster
        def cluster = [seed]

        // Explore around the seedpoint, adding to the queue
        while( !Q.isEmpty() ) {
            // Get the first element of the queue, as we will insert new points to visit at the end
            seed = Q.poll()
            // Find all rois that overlap with the current one
            def neighbors = candidates.findAll{ opm.getUtilities().isOverlapping( seed.roi, it.roi ) }

            // If neighbors were found, add them to the queue, so they can be visited as well, remove them from the candidates and add them to the growing cluster list
            if (neighbors.size() > 0) {
                println( "Found ${neighbors.size()} neighbors" )
                Q.addAll( neighbors )
                candidates.removeAll( neighbors )
                cluster.addAll( neighbors )
            }
        }
        // When the queue is empty, we have a cluster ready, this will loop if there are candidates left
        clusters.add( cluster )
    }
```

### Exporting the clusters

Now that we have the list of fields for each cluster in the `clusters` variable, we can finally export them for the current well
```groovy
   // Extract the list of fields inside each cluster
    def fieldsClusters = clusters.collect{ it.collect{ it.field } }
    
    println "Exporting clustered fields from Well ${well}"
    
    fieldsClusters.eachWithIndex() { clusterFields, clusterIndex->
        
        println "Cluster ${clusterIndex+1} is of size ${clusterFields.size()}"
        
        // getWellImage will recover the fused well (with the options we set in the builder)
        // but only for the fields we provide
        def imp = opm.getWellImage( well, clusterFields, null )

        def name = opm.getWellImageName( well ) + "_cluster-" + (clusterIndex+1)
        ij.IJ.saveAsTiff(imp, new File( save_directory, name + ".tif" ).getAbsolutePath() )

        imp.close()
    }
```

A full example of this script is available at
[ref]

```groovy
#@ File id (label="Folder containing Operetta Index file", style="Directory")
#@ File save_directory (label="Save directory", style="Directory")
#@ Integer downsample (label="Downsample factor")

def opm = new OperettaManager.Builder().setId( id )
        .setDownsample( downsample ) // Downsample the data as requested
        .useAveraging(true) // If there is downsampling, use averaging. This makes a much less noisy image but may be slower
        .useStitcher( true ) // Use Grid/Collection Stitching to stitch and fuse the fields for each well
        .setSaveFolder(save_directory)
        .build()

def wells = opm.getWells();

// Debug options, limit the range while testing the export. Uncomment to use

// Process only two wells
// wells = wells.take(2)

// Limit the range, use only the first channel and the first 3 timepoints
//opm.getRange().updateCRange("1")
//opm.getRange().updateTRange("1:3")

// Check what we have
println opm

// This will allow us to slightly enlarge the Rois in the case that 
// the dataset we are working with has fields with very little to no overlap
def overlapRatio = 0.1
wells.each { well ->
    // all the fields that are inside this well
    def fields = opm.getFields( well )
   
    // We need the top left coordinate, as this will be the (0,0) for this dataset
    def topLeft = opm.getUtilities().getTopLeftCoordinates( fields )

    // Pick up an ImageJ Rectangle Roi that defines each field and its position in the well
    def rois = fields.withIndex().collect{ field, idx ->
        def fieldID = field.getIndex().getValue()
        def (sX, sY, sZ, sC, sT, sXOut, sYOut, sZOut, sCOut, sTOut) = opm.getUtilities().getIODimensions()
        def origin = opm.getUtilities().getFieldAdjustedCoordinates(field, null, null, topLeft)

        def x = origin.getLongPosition(0)
        def y = origin.getLongPosition(1)
        def w = sXOut
        def h = sYOut

        def extraW = w * overlapRatio
        def extraH = h * overlapRatio
        x -= extraW/2
        y -= extraH/2
        w += extraW
        h += extraH
        def roi = new ij.gui.Roi( x, y, w, h )
        
        // Return a map with each field, an ID and the Roi we created
        return [id:idx, field:field, roi:roi]
    }

    // Define candidates that are available
    def candidates = rois.collect()

    // Define a list that will contain the discovered clusters
    def clusters = []

    // While there are available candidates
    while (!candidates.isEmpty() ) {
        // Take the last candidate as seed.
        seed = candidates.pop()

        // Prepare a queue which will contain all the fields to explore
        def Q = [] as Queue
        // Initialize this queue with the seed point
        Q.offer(seed)

        // Initialize this cluster, which contains the seed. This will contain the final list of fields that are part of this cluster
        def cluster = [seed]

        // Explore around the seedpoint, adding to the queue
        while( !Q.isEmpty() ) {
            // Get the first element of the queue, as we will insert new points to visit at the end
            seed = Q.poll()
            // Find all rois that overlap with the current one
            def neighbors = candidates.findAll{ opm.getUtilities().isOverlapping( seed.roi, it.roi ) }

            // If neighbors were found, add them to the queue, so they can be visited as well, remove them from the candidates and add them to the growing cluster list
            if (neighbors.size() > 0) {
                println( "Found ${neighbors.size()} neighbors" )
                Q.addAll( neighbors )
                candidates.removeAll( neighbors )
                cluster.addAll( neighbors )
            }
        }
        // When the queue is empty, we have a cluster ready, this will loop if there are candidates left
        clusters.add( cluster )
    }
    
   // Extract the list of fields inside each cluster
    def fieldsClusters = clusters.collect{ it.collect{ it.field } }
    
    println "Exporting clustered fields from Well ${well}"
    
    fieldsClusters.eachWithIndex() { clusterFields, clusterIndex->
        
        println "Cluster ${clusterIndex+1} is of size ${clusterFields.size()}"
        
        // getWellImage will recover the fused well (with the options we set in the builder)
        // but only for the fields we provide
        def imp = opm.getWellImage( well, clusterFields, null )

        def name = opm.getWellImageName( well ) + "_cluster-" + (clusterIndex+1)
        ij.IJ.saveAsTiff(imp, new File( save_directory, name + ".tif" ).getAbsolutePath() )

        imp.close()
    }
}

import ch.epfl.biop.operetta.OperettaManager
```
