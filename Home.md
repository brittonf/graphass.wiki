Welcome to the graphass wiki!
API CALLS:

These are done:
/linktypes
    PARAMS: nothing
    RETURNS:
        json array of linktype objects

/nodelabels
    PARAMS: nothing
    RETURNS:
        json array of label strings

/nodelabel_props
    PARAMS:
        label_list = json ["labelname1","labelname2"] -- since nodes can have 0, 1, or many labels, send over a blank array in json for global only, etc
    RETURNS:
        json array of property strings. If "[]" was sent, the "global" node schema will be sent. The "global" node schema is also added onto any other schema specified. If more than one label sent, this will return global schema plus the superset of node schemas of labels without duplicates



These are not done yet:
/node_names (for autocomplete, maybe other stuff)
    PARAMS:
        label_list = ["labelname1","labelname2"] -- since nodes can have 0, 1, or many labels, send over a blank array in json for none, etc
        sub_string = first few chars of possibles
    RETURNS:
        json array of node name strings of labelname1 OR labelname2, etc. Blank string is for unlabelled nodes, * is for all nodes

/node_props (used to prefill property form for an existing node)
    PARAMS:
        node_name = "nodename"  -- not sure if nodes should or can have same exact name if they have different labels, so not sure if this call needs a label arg, still need some thinking
    RETURNS:
        json object of single node's properties based on label schema in json '{ "name" : "boqwephus", "age" : "1232", "ass circumference" : "12 meters" }'

/link_props (used to prefill property form for an existing link)
    PARAMS:
        node_1_name = "nodename1"
        link_type = "linktype"
        node_2_name = "nodename2"
    RETURNS:
        json object of single link's properties
        im thinking that the only properties links will have is the articles that are cited as evidence for the link. Also i think articles should be nodes in their own right, so maybe the link properties can simply refer to a list of article nodes. Still needs some thinking




/merge
    PARAMS:
        path = json describing path to be merged into graph:
                [
                    {
                        "label" : ["Person"],
                        {
                            "name" : "asdasdasd",
                            "prop2" : "qweqwe",
                            "prop3" : "qweqwe",
                            "prop4" : "qweqwe",
                        }
                    },

                    {
                        "type" : "is_the_whatever_of",
                        {
                            "name" : "asdasdasd",
                            "prop2" : "qweqwe",
                            "prop3" : "qweqwe",
                            "prop4" : "qweqwe",
                        }
                    }.

                    [
                        {
                            "label" : ["City"],
                            {
                                "name" : "asdasdasd",
                                "prop2" : "qweqwe",
                                "prop3" : "qweqwe",
                                "prop4" : "qweqwe",
                            }
                        },
                        {
                            ...
                        },
                        {
                            ...
                        }
                    ]
                ]
    RETURNS:
        something on success, something different on failure
