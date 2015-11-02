```
public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
{
    List<NLPNode> nodeList = new ArrayList<>();
    NLPNode d0 = nodes[predicateID];
    nodeList.addAll(d0.getSubNodeList().stream().filter(n->!n.equals(d0)).collect(Collectors.toList()));
    for (NLPNode ancestor : d0.getAncestorSet()) {
        for (int i = 0; i < ancestor.getDependentList().size(); i++) {
            NLPNode node = ancestor.getDependentList().get(i);
            if (!node.equals(d0) && !nodeList.contains(node))
                nodeList.add(node);
        }
    }
    return nodeList;
}
```