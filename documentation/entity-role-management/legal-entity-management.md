> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/entity_role_management_after_refactor/legal_entity_management)

# 法人实体管理

## 法人实体准备

### 法人实体准备步骤

要准备法人实体，合作伙伴应：

1. **搜索法人实体（可选）**：合作伙伴可以使用 `GET /entities/vendor/legal-entities` 搜索现有法人实体。此 endpoint 基于国家和公司名称参数从法人实体数据提供商获取数据。

2. **准备法人实体（可选）**：合作伙伴可以使用 `POST /entities/vendor/legal-entities` 准备法人实体的数据，该接口从外部提供商订购数据。这将返回一个唯一的搜索 ID，用于后续请求。合作伙伴必须等待数据准备就绪后才能继续下一步。此过程可能需要一些时间，因为它取决于外部提供商的数据交付时间。

   准备流程经历多个状态，合作伙伴可以跟踪这些状态：
   - `PREPARING` - 与提供商发起法人实体搜索时的初始状态。
   - `WAITING_FOR_DATA` - 系统正在等待提供商交付基本实体数据。
   - `READY_DATA` - 基本实体数据已收到，但文档仍在等待中。
   - `WAITING_FOR_DOCUMENTS` - 系统正在等待提供商交付实体文档。
   - `READY_DOCUMENTS` - 文档已收到，但某些数据可能仍在处理中。
   - `COMPLETED` - 数据和文档均已成功收集并可供使用。
   - `FAILED` - 提供商无法检索请求的数据或文档。
   - `ERROR` - 数据收集过程中发生错误。

   合作伙伴可以使用 `GET /entities/vendor/legal-entities/{searchId}` 检查当前状态。当状态为 `COMPLETED` 时，合作伙伴可以继续下一步创建法人实体。

3. **创建法人实体**：使用 `POST /entities/legal-entities` 创建法人实体。合作伙伴有两种选择：
   - 使用从提供商收到的数据（推荐）
   - 不使用提供商手动输入数据

   如果合作伙伴决定使用提供商的数据，必须在请求中包含 `searchId`。此 `searchId` 使系统能够自动从提供商检索文档（如果存在），并帮助进行数据验证。`searchId` 将法人实体链接到提供商的数据源。

   有关法人实体创建流程的详细信息，包括验证场景和业务结果，请参阅[法人实体创建流程](/documentation/entity_role_management_after_refactor/legal_entity_create_process)。有关更新现有法人实体的信息，请参阅[法人实体更新流程](/documentation/entity_role_management_after_refactor/legal_entity_update_process)。

4. **添加受益所有人**：使用 `POST /entities/{legalEntityId}/beneficial-owners` 为法人实体创建受益所有人。与法人实体创建类似，受益所有人的字段也可以使用从提供商收到的数据填充。这确保了法人实体数据与其受益所有人之间的一致性。

   有关受益所有人创建流程的详细信息，请参阅[受益所有人创建流程](/documentation/entity_role_management_after_refactor/beneficial_owner_create_process)。有关更新现有受益所有人的信息，请参阅[受益所有人更新流程](/documentation/entity_role_management_after_refactor/beneficial_owner_update_process)。

5. **添加法定代表人**：使用 `POST /entities/{legalEntityId}/legal-representatives` 添加法定代表人。与受益所有人一样，法定代表人的字段也可以使用从提供商收到的数据填充。这保持了法人实体各方面数据的一致性和准确性。

   有关法定代表人创建流程的详细信息，请参阅[法定代表人创建流程](/documentation/entity_role_management_after_refactor/legal_representative_create_process)。

   **重要说明：** 如果没有向法人实体添加受益所有人（类型 `REAL_UBO_25`），在入驻流程中系统将根据法定代表人的数据自动创建虚拟受益所有人（类型 `FICTIVE_UBO`）。这确保法人实体始终具有关联的受益所有人以满足合规目的。当这些虚拟受益所有人被自动创建时，合作伙伴将收到相应的通知。

6. **上传文档**：使用 `POST /v2/documents` 上传必需的法人实体文档，`resourceType` 设置为 `LEGAL_ENTITY`。

   **重要说明：** 如果法人实体是使用带有 `searchId` 的提供商数据创建的，某些文档可能已自动添加到法人实体中。合作伙伴将通过适当的通知收到有关这些文档的信息。建议检查哪些文档已自动添加，并上传入驻流程所需的任何缺失文档。

   必需的文档类型可能包括：
   - `CURRENT_REGISTRY_EXTRACT`
   - `SHAREHOLDER_LIST`
   - `PARTNERSHIP_AGREEMENT`
   - `TRANSPARENCY_REGISTER_EXTRACT`
   - `BUSINESS_REGISTRATION`
   - `STATUTE`

有关法人实体客户入驻流程的详细信息，包括验证场景和序列图，请参阅[入驻](/documentation/entity_role_management_after_refactor/onboarding)。

## 法人实体文档类型

有关法人实体文档类型的详细信息，包括注册信息、所有权文档、组织文档和税务文档，请参阅[文档管理](/documentation/entity_role_management_after_refactor/document_management)。
