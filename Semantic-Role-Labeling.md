```
public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
{
    List<NLPNode> nodeList = new ArrayList<>();
    NLPNode d0 = nodes[predicateID];
    nodeList.addAll(d0.getSubNodeList().stream().filter(n->!n.equals(d0)).collect(Collectors.toList()));
    nodeList.addAll(d0.getAncestorSet().stream().filter(n -> !n.equals(d0) && nodeList.contains(n)).collect(Collectors.toList()));
    return nodeList;
}
```