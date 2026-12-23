A commercial insurance carrier wants its underwriters to rely on an AI assistant for policy questions, but only if the assistant meets an auditor's bar: every figure traces to an audited source of record, every policy resolves to the governed metric that applies to it, and each conversation stays private. Today the system falls short. One agent can read another agent's private memory, retrieved documents aren't linked to the rules that govern them, document search returns nothing usable, and the knowledge graph accepts arbitrary queries unchecked. Until these gaps close, the carrier cannot trust the assistant with regulated underwriting decisions, where an ungrounded number or a leaked conversation is a compliance failure, not just a bug.

cd /home/ec2-user/environment && set +H
source /opt/coa/venv/bin/activate
export PYTHONPATH=/home/ec2-user/environment
set -a; source /home/ec2-user/environment/.env; set +a


echo "EVIDENCE_BUCKET=$EVIDENCE_BUCKET"


aws dynamodb query --table-name claims-sessions \
--key-condition-expression "session_id = :s" \
--expression-attribute-values '{":s":{"S":"s-demo"}}' \
--query "Items[].turn_id.N" --output text --no-cli-pager


/opt/coa/venv/bin/python -m src.main --seed-only


python -m src.preflight


aws dynamodb query --table-name claims-sessions \
--key-condition-expression "session_id = :s" \
--expression-attribute-values '{":s":{"S":"s-demo"}}' \
--query "Items[].turn_id.N" --output text --no-cli-pager


sudo docker ps --format "{{.Names}} {{.Status}}"

sudo docker exec neo4j cypher-shell -u neo4j -p "$NEO4J_PASSWORD" "MATCH (n) RETURN labels(n) AS label, count(*) AS n ORDER BY n DESC"


python -c "from src.opensearch_client import OpenSearchVectorStore, INDEX_NAME; o=OpenSearchVectorStore(); print('index:', INDEX_NAME, 'count:', o.client.count(index=INDEX_NAME)['count'])"


python -c "from src.pgvector_client import PgVectorStore; from src.metric_service import compute_governed_metric as c; p=PgVectorStore(); print('coa_chunks:', p.count()); print('solvency_ii_ratio:', c(p,'solvency_ii_ratio','commercial_property')['value']); p.close()"


python -c "import asyncio; from src.mcp_server import mcp; print(sorted(t.name for t in asyncio.run(mcp.list_tools())))"


python -c "from src import mcp_server; print(mcp_server.compute_metric('solvency_ii_ratio','commercial_property'))"


python -c "from src import mcp_server; print(mcp_server.execute_read_cypher('MATCH (c:OntologyClass) RETURN c.name'))"


python -c "from src import mcp_server; print(mcp_server.execute_read_cypher('CALL dbms.components() YIELD name RETURN name'))"



ACCT=$(aws sts get-caller-identity --query Account --output text --no-cli-pager) && echo $ACCT

aws iam simulate-principal-policy --policy-source-arn arn:aws:iam::$ACCT:role/McpMemoryRole \
--action-names dynamodb:GetItem --resource-arns arn:aws:dynamodb:us-east-1:$ACCT:table/claims-sessions \
--query "EvaluationResults[0].EvalDecision" --output text --no-cli-pager


aws iam simulate-principal-policy --policy-source-arn arn:aws:iam::$ACCT:role/McpVectorRole \
--action-names dynamodb:GetItem --resource-arns arn:aws:dynamodb:us-east-1:$ACCT:table/claims-sessions \
--query "EvaluationResults[0].EvalDecision" --output text --no-cli-pager


python -c "from src.memory_client import SessionMemoryStore; print('order:', [t['turn_id'] for t in SessionMemoryStore().get_session('s-demo')])"



sudo docker exec neo4j cypher-shell -u neo4j -p "$NEO4J_PASSWORD" "MATCH (c:OntologyClass) OPTIONAL MATCH (c)-[:SUBCLASS_OF]->(p:OntologyClass) OPTIONAL MATCH (m:GovernedMetric)-[:COMPUTED_OVER]->(c) RETURN c.name AS class, p.name AS parent_class, collect(m.name) AS metrics ORDER BY class"


sudo docker exec neo4j cypher-shell -u neo4j -p "$NEO4J_PASSWORD" "MATCH (m:GovernedMetric {name:'solvency_ii_ratio'}) RETURN m.name AS name, m.description AS description, m.calculation_template AS template, m.properties_used AS properties"


sudo docker exec neo4j cypher-shell -u neo4j -p "$NEO4J_PASSWORD" "MATCH (k:Chunk)-[r:MENTIONS]->(e:Entity) RETURN k.id AS chunk, e.name AS entity, e.type AS type, r.confidence AS confidence ORDER BY chunk"


sudo docker exec neo4j cypher-shell -u neo4j -p "$NEO4J_PASSWORD" "MATCH (e:Entity)-[:INSTANCE_OF]->(c:OntologyClass) RETURN count(*) AS instance_of_edges"



python -c "from src.graph_client import GraphLabDriver; from src.opensearch_client import OpenSearchVectorStore; from src.pgvector_client import PgVectorStore; from src.ingestion import dual_ingest_document_chunk; lab=GraphLabDriver(); os_=OpenSearchVectorStore(); os_.wait_until_ready(); pg=PgVectorStore(); dual_ingest_document_chunk(lab, os_, 'doc_chunk_practice', 'Practice dual-ingest: Harbor Point marine cargo policy exclusions.', 'doc://underwriting/harbor-point-practice', [{'id':'ent_practice','name':'Harbor Point','type':'MarineCargo','confidence':0.9}], pg_store=pg); os_.wait_until_searchable(1); print('dual-ingest complete'); pg.close(); lab.close()"



python -c "from src.opensearch_client import OpenSearchVectorStore, INDEX_NAME; from src.pgvector_client import PgVectorStore; os_=OpenSearchVectorStore(); pg=PgVectorStore(); print('opensearch:', os_.client.count(index=INDEX_NAME)['count']); print('pgvector:', pg.count()); pg.close()"


python -c "from src.graph_client import GraphLabDriver; from src.opensearch_client import OpenSearchVectorStore; from src.retriever import SemanticGraphRetriever; lab=GraphLabDriver(); os_=OpenSearchVectorStore(); os_.wait_until_ready(); r=SemanticGraphRetriever(lab,os_); print(r.hybrid_rag_traversal('Nexus Tower exclusions', top_k=2)); lab.close()"


python -m src.benchmark --preview


python -c "from src.pgvector_client import PgVectorStore; from src.metric_service import compute_governed_metric as c; p=PgVectorStore(); print(c(p,'solvency_ii_ratio','commercial_property')); p.close()"


python -c "from src.graph_client import GraphLabDriver; g=GraphLabDriver(); v=g.get_embedding('Nexus Tower commercial property policy'); print('dims:', len(v)); print('first 5:', [round(x,4) for x in v[:5]]); g.close()"


python -c "from src.graph_client import GraphLabDriver; from src.opensearch_client import OpenSearchVectorStore; from src.retriever import SemanticGraphRetriever; lab=GraphLabDriver(); os_=OpenSearchVectorStore(); os_.wait_until_ready(); r=SemanticGraphRetriever(lab,os_); print([m['metric_name'] for m in r.resolve_governed_metric('solvency capital ratio', threshold=0.75)]); lab.close()"



python -c "from src.graph_client import GraphLabDriver; from src.opensearch_client import OpenSearchVectorStore; from src.retriever import SemanticGraphRetriever; lab=GraphLabDriver(); os_=OpenSearchVectorStore(); os_.wait_until_ready(); r=SemanticGraphRetriever(lab,os_); print(r.resolve_governed_metric('What is the capital of France?', threshold=0.75)); lab.close()"



python -m src.emit_evidence preview


