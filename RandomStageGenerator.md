- RandomStageGenerator
```csharp
using System.Collections.Generic;
using UnityEngine;

public class RandomStageGenerator : MonoBehaviour
{
    [SerializeField] private GameObject[] platformPrefabs;
    [SerializeField] private int[] platformCounts;
    [SerializeField] private float minDistanceBetweenPlatforms;
    [SerializeField] private float yThreshold;

    private List<GameObject> spawnedPlatforms = new List<GameObject>();

    private void Start()
    {
        CreateStage();
    }

    private void CreateStage()
    {
        for (int i = 0; i < platformPrefabs.Length; i++)
        {
            for (int j = 0; j < platformCounts[i]; j++)
            {
                GameObject platform = Instantiate(platformPrefabs[i]);
                Vector3 position;

                do
                {
                    position = new Vector3(Random.Range(-5f, 5f), Random.Range(-5f, 5f), 0f);
                } while (IsPositionValid(position) == false);

                platform.transform.position = position;
                spawnedPlatforms.Add(platform);
            }
        }
    }

    private bool IsPositionValid(Vector3 position)
    {
        foreach (GameObject platform in spawnedPlatforms)
        {
            if (Vector3.Distance(platform.transform.position, position) < minDistanceBetweenPlatforms)
            {
                return false;
            }

            if (Mathf.Abs(platform.transform.position.y - position.y) < yThreshold)
            {
                return false;
            }
        }

        return true;
    }
}
```

- 랜덤 Seed를 도입한 RandomStageGenerator

```csharp
using System.Collections.Generic;
using UnityEngine;

public class RandomStageGenerator : MonoBehaviour
{
    [SerializeField] private GameObject[] platformPrefabs;
    [SerializeField] private int[] platformCounts;
    [SerializeField] private float minDistanceBetweenPlatforms;
    [SerializeField] private float yThreshold;
    [SerializeField] private int seed;

    private List<GameObject> spawnedPlatforms = new List<GameObject>();

    private void Start()
    {
        Random.InitState(seed);
        CreateStage();
    }

    private void CreateStage()
    {
        for (int i = 0; i < platformPrefabs.Length; i++)
        {
            for (int j = 0; j < platformCounts[i]; j++)
            {
                GameObject platform = Instantiate(platformPrefabs[i]);
                Vector3 position;

                do
                {
                    position = new Vector3(Random.Range(-5f, 5f), Random.Range(-5f, 5f), 0f);
                } while (IsPositionValid(position) == false);

                platform.transform.position = position;
                spawnedPlatforms.Add(platform);
            }
        }
    }

    private bool IsPositionValid(Vector3 position)
    {
        foreach (GameObject platform in spawnedPlatforms)
        {
            if (Vector3.Distance(platform.transform.position, position) < minDistanceBetweenPlatforms)
            {
                return false;
            }

            if (Mathf.Abs(platform.transform.position.y - position.y) < yThreshold)
            {
                return false;
            }
        }

        return true;
    }
}
```

- 플레이어 정보를 이용한 도달 가능 여부 체크 추가

```csharp
[SerializeField] private float playerJumpForce;
[SerializeField] private float playerSpeed;

private float maxJumpHeight;
private float maxJumpDistance;

private void Start()
{
    Random.InitState(seed);
    maxJumpHeight = (playerJumpForce * playerJumpForce) / (2 * Physics.gravity.magnitude);
    maxJumpDistance = (2 * playerJumpForce * playerSpeed) / Physics.gravity.magnitude;

    CreateStage();
}

private bool IsPositionValid(Vector3 position)
{
    ...
    if (Vector3.Distance(platform.transform.position, position) > maxJumpDistance)
    {
        return false;
    }

    if (Mathf.Abs(platform.transform.position.y - position.y) > maxJumpHeight)
    {
        return false;
    }
    ...
}
```

- 너비우선 탐색을 이용하여 모든 발판들의 도달 가능 여부를 확인하는 코드

```csharp
private void Start()
{
    Random.InitState(seed);
    maxJumpHeight = (playerJumpForce * playerJumpForce) / (2 * Physics.gravity.magnitude);
    maxJumpDistance = (2 * playerJumpForce * playerSpeed) / Physics.gravity.magnitude;

    CreateStage();

    if (IsStagePlayable() == false)
    {
        Debug.LogError("The generated stage is not playable. Please regenerate the stage.");
    }
}

private void CreateStage()
{
    ...
    platform.transform.position = position;
    platform.GetComponent<Platform>().SetIndex(spawnedPlatforms.Count); // 각 발판에 인덱스를 부여합니다.
    spawnedPlatforms.Add(platform);
    ...
}

private bool IsStagePlayable()
{
    bool[] visited = new bool[spawnedPlatforms.Count]; // 방문한 발판을 체크하는 배열입니다.

    Queue<int> queue = new Queue<int>();
    queue.Enqueue(0); // 0번째 발판부터 BFS를 시작합니다.
    visited[0] = true;

    while (queue.Count > 0)
    {
        int current = queue.Dequeue();

        for (int i = 0; i < spawnedPlatforms.Count; i++)
        {
            if (visited[i] == false && IsReachable(spawnedPlatforms[current].transform.position, spawnedPlatforms[i].transform.position))
            {
                queue.Enqueue(i);
                visited[i] = true;
            }
        }
    }

    // 모든 발판을 방문했다면 스테이지는 플레이 가능합니다.
    for (int i = 0; i < visited.Length; i++)
    {
        if (visited[i] == false)
        {
            return false;
        }
    }

    return true;
}

private bool IsReachable(Vector3 from, Vector3 to)
{
    // 발판 간의 거리와 높이 차이를 체크하여 도달 가능한지 확인합니다.
    return Vector3.Distance(from, to) <= maxJumpDistance && Mathf.Abs(from.y - to.y) <= maxJumpHeight;
}
```

- 사라지는 발판 만들기

```csharp
using UnityEngine;

public class BlinkingPlatform : MonoBehaviour
{
    [SerializeField] private float onTime = 1f;
    [SerializeField] private float offTime = 1f;

    private void Start()
    {
        StartCoroutine(Blink());
    }

    private IEnumerator Blink()
    {
        while(true)
        {
            yield return new WaitForSeconds(onTime);
            GetComponent<Renderer>().enabled = false; // 발판을 보이지 않게 합니다.
            GetComponent<Collider2D>().enabled = false; // 발판의 충돌체를 비활성화하여 플레이어가 통과할 수 있게 합니다.
            
            yield return new WaitForSeconds(offTime);
            GetComponent<Renderer>().enabled = true; // 발판을 다시 보이게 합니다.
            GetComponent<Collider2D>().enabled = true; // 발판의 충돌체를 활성화하여 플레이어가 서 있을 수 있게 합니다.
        }
    }
}
```

- Blinking 발판 주위에는 다른 발판이 생성될 수 없도록 하는 코드

```csharp
// BlinkingPlatform.cs
public class BlinkingPlatform : MonoBehaviour
{
    [SerializeField] private float exclusionRadius = 5f; // 이 범위 내에는 다른 발판이 생성되지 않습니다.

    public float ExclusionRadius => exclusionRadius;

    ...
}

// RandomStageGenerator.cs
private bool IsPositionValid(Vector3 position, GameObject platformPrefab)
{
    ...
    if (platformPrefab.GetComponent<BlinkingPlatform>() != null) // 생성할 발판이 BlinkingPlatform인 경우
    {
        // 다른 발판과의 거리가 BlinkingPlatform의 exclusionRadius보다 작은 경우에는 그 위치에 발판을 생성하지 않습니다.
        foreach (GameObject platform in spawnedPlatforms)
        {
            if (Vector3.Distance(platform.transform.position, position) < platformPrefab.GetComponent<BlinkingPlatform>().ExclusionRadius)
            {
                return false;
            }
        }
    }
    else // 생성할 발판이 일반 발판인 경우
    {
        foreach (GameObject platform in spawnedPlatforms)
        {
            // BlinkingPlatform 주변에는 발판을 생성하지 않습니다.
            BlinkingPlatform blinkingPlatform = platform.GetComponent<BlinkingPlatform>();
            if (blinkingPlatform != null && Vector3.Distance(platform.transform.position, position) < blinkingPlatform.ExclusionRadius)
            {
                return false;
            }

            ...
        }
    }

    return true;
}
```


- 버전 2

```csharp
public class RandomStageGenerator : MonoBehaviour
{
    public GameObject[] platforms; // 발판 Prefabs
    public GameObject blinkingPlatform; // BlinkingPlatform Prefab
    public int[] platformCounts; // 각 발판의 개수
    public float minDistance; // 발판끼리의 최소 거리
    public float yThreshold; // y좌표의 차가 이 값 이하일 때 다른 발판이 존재할 수 없음
    public int randomSeed; // 랜덤 시드
    public float blinkingPlatformPadding; // BlinkingPlatform 주변에 다른 발판이 생성되지 않는 영역의 크기
    public int blinkingPlatformCount; // BlinkingPlatform의 개수

    private List<Vector3> platformPositions = new List<Vector3>(); // 생성된 발판의 위치를 저장하는 리스트
    public float difficultyFactor; // 발판의 도달 난이도에 대한 계수
    public float countFactor; // 발판의 수에 대한 계수

    private List<GameObject> platformObjects = new List<GameObject>(); // 생성된 발판의 GameObject를 저장하는 리스트

    ...

    private void GenerateStage()
    {
        ...

        for (int i = 0; i < platforms.Length; i++)
        {
            for (int j = 0; j < platformCounts[i]; j++)
            {
                ...

                GameObject platform = Instantiate(platforms[i], position, Quaternion.identity);
                platformObjects.Add(platform);
                ...
            }
        }

        // 모든 발판이 연결되어 있는지 확인합니다.
        CheckAllPlatformsReachable();

        // Stage의 난이도를 결정합니다.
        float difficulty = CalculateDifficulty();
        Debug.Log("Stage Difficulty: " + difficulty);
    }

    private void CheckAllPlatformsReachable()
    {
        // BFS를 이용하여 모든 발판이 연결되어 있는지 확인합니다.

        Queue<GameObject> queue = new Queue<GameObject>();
        HashSet<GameObject> visited = new HashSet<GameObject>();

        queue.Enqueue(platformObjects[0]);

        while (queue.Count > 0)
        {
            GameObject current = queue.Dequeue();
            visited.Add(current);

            foreach (GameObject platform in platformObjects)
            {
                if (!visited.Contains(platform) && IsReachable(current, platform))
                {
                    queue.Enqueue(platform);
                }
            }
        }

        if (visited.Count == platformObjects.Count)
        {
            Debug.Log("All platforms are reachable");
        }
        else
        {
            Debug.Log("All platforms are not reachable");
        }
    }

    private bool IsReachable(GameObject from, GameObject to)
    {
        // 'from' 발판에서 'to' 발판으로 도달 가능한지를 결정하는 로직을 구현합니다.
        // 이 부분은 당신의 게임의 요구사항에 따라 다르게 구현될 수 있습니다.
        return true;
    }

    private float CalculateDifficulty()
    {
        float difficulty = 0f;

        foreach (GameObject platform in platformObjects)
        {
            // 발판의 도달 난이도를 계산합니다.
            float distance = Vector3.Distance(platform.transform.position, Vector3.zero);
            difficulty += distance * difficultyFactor;
        }

        // 발판의 수를 고려하여 난이도를 계산합니다.
        difficulty += platformObjects.Count * countFactor;

        return difficulty;
    }
}

private void GenerateStage()
    {
        Vector3 lastPosition = Vector3.zero;

        for (int i = 0; i < platforms.Length; i++)
        {
            for (int j = 0; j < platformCounts[i]; j++)
            {
                Vector3 position;

                // y좌표의 차가 yThreshold 이하일 때까지 새로운 위치를 찾습니다.
                do
                {
                    position = new Vector3(Random.Range(-5f, 5f), lastPosition.y + Random.Range(minDistance, minDistance + 5f), 0f);
                }
                while (Mathf.Abs(lastPosition.x - position.x) < yThreshold);

                Instantiate(platforms[i], position, Quaternion.identity);
                platformPositions.Add(position);
                lastPosition = position;

                // 일정 확률로 BlinkingPlatform을 생성합니다.
                if (Random.Range(0, 100) < blinkingPlatformCount)
                {
                    Vector3 blinkingPosition;

                    // BlinkingPlatform 주변에 다른 발판이 생성되지 않게 padding을 적용합니다.
                    float minX = position.x - blinkingPlatformPadding;
                    float maxX = position.x + blinkingPlatformPadding;

                    do
                    {
                        blinkingPosition = new Vector3(Random.Range(-5f, 5f), position.y + Random.Range(minDistance, minDistance + 5f), 0f);
                    }
                    while (blinkingPosition.x > minX && blinkingPosition.x < maxX);

                    Instantiate(blinkingPlatform, blinkingPosition, Quaternion.identity);
                    platformPositions.Add(blinkingPosition);
                    lastPosition = blinkingPosition;
                }
            }
        }

        // 모든 발판이 연결되어 있는지 확인합니다.
        CheckAllPlatformsReachable();
    }
public class RandomStageGenerator : MonoBehaviour
{
    ...
    public float difficultyFactor; // 발판의 도달 난이도에 대한 계수
    public float countFactor; // 발판의 수에 대한 계수

    private List<GameObject> platformObjects = new List<GameObject>(); // 생성된 발판의 GameObject를 저장하는 리스트

    ...

    private void GenerateStage()
    {
        ...

        for (int i = 0; i < platforms.Length; i++)
        {
            for (int j = 0; j < platformCounts[i]; j++)
            {
                ...

                GameObject platform = Instantiate(platforms[i], position, Quaternion.identity);
                platformObjects.Add(platform);
                ...
            }
        }

        // 모든 발판이 연결되어 있는지 확인합니다.
        CheckAllPlatformsReachable();

        // Stage의 난이도를 결정합니다.
        float difficulty = CalculateDifficulty();
        Debug.Log("Stage Difficulty: " + difficulty);
    }

    private void CheckAllPlatformsReachable()
    {
        // BFS를 이용하여 모든 발판이 연결되어 있는지 확인합니다.

        Queue<GameObject> queue = new Queue<GameObject>();
        HashSet<GameObject> visited = new HashSet<GameObject>();

        queue.Enqueue(platformObjects[0]);

        while (queue.Count > 0)
        {
            GameObject current = queue.Dequeue();
            visited.Add(current);

            foreach (GameObject platform in platformObjects)
            {
                if (!visited.Contains(platform) && IsReachable(current, platform))
                {
                    queue.Enqueue(platform);
                }
            }
        }

        if (visited.Count == platformObjects.Count)
        {
            Debug.Log("All platforms are reachable");
        }
        else
        {
            Debug.Log("All platforms are not reachable");
        }
    }

    private bool IsReachable(GameObject from, GameObject to)
    {
        // 'from' 발판에서 'to' 발판으로 도달 가능한지를 결정하는 로직을 구현합니다.
        // 이 부분은 당신의 게임의 요구사항에 따라 다르게 구현될 수 있습니다.
        return true;
    }

    private float CalculateDifficulty()
    {
        float difficulty = 0f;

        foreach (GameObject platform in platformObjects)
        {
            // 발판의 도달 난이도를 계산합니다.
            float distance = Vector3.Distance(platform.transform.position, Vector3.zero);
            difficulty += distance * difficultyFactor;
        }

        // 발판의 수를 고려하여 난이도를 계산합니다.
        difficulty += platformObjects.Count * countFactor;

        return difficulty;
    }
}
```

- 버전 3

```csharp
public class StageGenerator : MonoBehaviour
{
    public GameObject platformPrefab;
    public GameObject blinkingPlatformPrefab;
    public float minDistanceBetweenPlatforms;
    public float yThreshold;
    public float playerJumpHeight;
    public float playerMoveSpeed;
    public int difficultyLevel;
    public int seed;

    private List<GameObject> platforms = new List<GameObject>();

    void Start()
    {
        Random.InitState(seed);
        GenerateStage();
    }

    void GenerateStage()
    {
        ClearStage();
        
        while (!IsStageClearable())
        {
            ClearStage();
            GeneratePlatforms();
        }
    }

    void GeneratePlatforms()
    {
        // Based on the difficulty level, generate platforms
        int numberOfPlatforms = difficultyLevel * 10;

        for (int i = 0; i < numberOfPlatforms; i++)
        {
            Vector2 position = GeneratePlatformPosition();
            GameObject platform = Instantiate(GetRandomPlatform(), position, Quaternion.identity); // Choose platform type randomly
            platforms.Add(platform);
        }
    }

    GameObject GetRandomPlatform()
    {
        // Randomly choose between a normal platform and a blinking platform
        int rand = Random.Range(0, 10);
        return rand < 2 ? blinkingPlatformPrefab : platformPrefab; // 20% chance for a blinking platform
    }

    Vector2 GeneratePlatformPosition()
    {
        // Generate a random position based on the game area
        float x = Random.Range(-10, 10);
        float y = Random.Range(-10, 10);

        // Check if the position is valid
        foreach (GameObject platform in platforms)
        {
            Vector2 distance = new Vector2(x - platform.transform.position.x, y - platform.transform.position.y);
            if (distance.magnitude < minDistanceBetweenPlatforms || Mathf.Abs(distance.y) < yThreshold)
            {
                // If not, generate a new position
                return GeneratePlatformPosition();
            }
        }

        return new Vector2(x, y);
    }

    bool IsStageClearable()
    {
        // Use BFS to check if the stage is clearable
        Queue<GameObject> queue = new Queue<GameObject>();
        HashSet<GameObject> visited = new HashSet<GameObject>();

        queue.Enqueue(platforms[0]);
        visited.Add(platforms[0]);

        while (queue.Count > 0)
        {
            GameObject current = queue.Dequeue();

            if (current.transform.position.y >= 10)
            {
                // Reached the top platform
                return true;
            }

            foreach (GameObject platform in platforms)
            {
                if (visited.Contains(platform))
                {
                    continue;
                }

                Vector2 distance = current.transform.position - platform.transform.position;
                if (Mathf.Abs(distance.y) <= playerJumpHeight && distance.magnitude <= playerMoveSpeed)
                {
                    // The platform is reachable
                    queue.Enqueue(platform);
                    visited.Add(platform);
                }
            }
        }

        // The top platform is not reachable
        return false;
    }

    void ClearStage()
    {
        foreach (GameObject platform in platforms)
        {
            Destroy(platform);
        }

        platforms.Clear();
    }
}
```

- 버전 4

```csharp
public class StageGenerator : MonoBehaviour
{
    public GameObject platformPrefab;
    public GameObject blinkingPlatformPrefab;
    public float minDistanceBetweenPlatforms;
    public float yThreshold;
    public float playerJumpHeight;
    public float playerMoveSpeed;
    public int difficultyLevel;
    public int seed;

    private List<GameObject> platforms = new List<GameObject>();
    private List<GameObject> blinkingPlatforms = new List<GameObject>();

    void Start()
    {
        Random.InitState(seed);
        GenerateStage();
    }

    void GenerateStage()
    {
        ClearStage();
        
        while (!IsStageClearable())
        {
            ClearStage();
            GeneratePlatforms();
        }
    }

    void GeneratePlatforms()
    {
        // Based on the difficulty level, generate platforms
        int numberOfPlatforms = difficultyLevel * 10;

        for (int i = 0; i < numberOfPlatforms; i++)
        {
            Vector2 position = GeneratePlatformPosition();
            GameObject platform = Instantiate(GetRandomPlatform(), position, Quaternion.identity); // Choose platform type randomly
            platforms.Add(platform);

            if (platform == blinkingPlatformPrefab)
            {
                blinkingPlatforms.Add(platform);
            }
        }
    }

    GameObject GetRandomPlatform()
    {
        // Randomly choose between a normal platform and a blinking platform
        int rand = Random.Range(0, 10);
        return rand < 2 ? blinkingPlatformPrefab : platformPrefab; // 20% chance for a blinking platform
    }

    Vector2 GeneratePlatformPosition()
    {
        // Generate a random position based on the game area
        float x = Random.Range(-10, 10);
        float y = Random.Range(-10, 10);

        // Check if the position is valid
        foreach (GameObject platform in platforms)
        {
            Vector2 distance = new Vector2(x - platform.transform.position.x, y - platform.transform.position.y);
            if (distance.magnitude < minDistanceBetweenPlatforms || Mathf.Abs(distance.y) < yThreshold)
            {
                // If not, generate a new position
                return GeneratePlatformPosition();
            }

            // Check if the platform is a blinking platform and if so, ensure there are no other platforms around it
            if (blinkingPlatforms.Contains(platform) && distance.magnitude < minDistanceBetweenPlatforms)
            {
                // If not, generate a new position
                return GeneratePlatformPosition();
            }
        }

        return new Vector2(x, y);
    }

    bool IsStageClearable()
    {
        // Use BFS to check if the stage is clearable
        Queue<GameObject> queue = new Queue<GameObject>();
        HashSet<GameObject> visited = new HashSet<GameObject>();

        queue.Enqueue(platforms[0]);
        visited.Add(platforms[0]);

        while (queue.Count > 0)
        {
            GameObject current = queue.Dequeue();

            if (current.transform.position.y >= 10)
            {
                // Reached the top platform
                return true;
            }

            foreach (GameObject platform in platforms)
            {
                if (visited.Contains(platform))
                {
                    continue;
                }

                Vector2 distance = current.transform.position - platform.transform.position;
                if (Mathf.Abs(distance.y) <= playerJumpHeight && distance.magnitude <= playerMoveSpeed)
                {
                    // The platform is reachable
                    queue.Enqueue(platform);
                    visited.Add(platform);
                }
            }
        }

        // The top platform is not reachable
        return false;
    }

    void ClearStage()
    {
        foreach (GameObject platform in platforms)
        {
            Destroy(platform);
        }

        platforms.Clear();
        blinkingPlatforms.Clear();
    }
}
```

- 10/31
```csharp
public class StageGenerator : MonoBehaviour
{
    [System.Serializable]
    public class PrefabCount
    {
        public GameObject prefab;
        public int count;
        public bool isFlicker; 
    }

    public PrefabCount[] prefabs;
    public float minYDistance;
    public float yThreshold;
    public int randomSeed;
    public float playerJumpPower;
    public int difficulty; // Difficulty from 1 to 10

    private List<GameObject> platforms;

    void Start()
    {
        platforms = new List<GameObject>();

        GenerateStage();

        while (!IsStageClearable())
        {
            foreach (GameObject platform in platforms)
            {
                Destroy(platform);
            }

            platforms.Clear();

            GenerateStage();
        }
    }

    private void GenerateStage()
    {
        Random.InitState(randomSeed);

        float y = 0;

        foreach (PrefabCount pc in prefabs)
        {
            for (int i = 0; i < pc.count; i++)
            {
                float x = Random.Range(-10, 10);

                // Increase y coordinate based on jump power and difficulty
                y += playerJumpPower * (difficulty / 10.0f) + Random.Range(0, playerJumpPower * (1 - difficulty / 10.0f));

                if (pc.isFlicker)
                {
                    y += playerJumpPower;
                }

                GameObject platform = Instantiate(pc.prefab, new Vector3(x, y, 0), Quaternion.identity);
                platforms.Add(platform);
            }
        }

        SortPlatformsByY();
    }

    private bool ExistsPlatformWithSimilarY(float y)
    {
        foreach (GameObject platform in platforms)
        {
            if (Mathf.Abs(platform.transform.position.y - y) < yThreshold)
            {
                return true;
            }
        }

        return false;
    }

    private void SortPlatformsByY()
    {
        platforms.Sort((p1, p2) => p1.transform.position.y.CompareTo(p2.transform.position.y));
    }

    private bool IsStageClearable()
    {
        for (int i = 0; i < platforms.Count - 1; i++)
        {
            if (Mathf.Abs(platforms[i+1].transform.position.y - platforms[i].transform.position.y) > playerJumpPower)
            {
                return false;
            }
        }

        return true;
    }
}


public class FlickerPlatform : MonoBehaviour
{
    public float flickerTime = 2.0f; // Time in seconds between flickers

    private float timer = 0.0f; // Timer for flickering

    void Update()
    {
        timer += Time.deltaTime;

        if (timer >= flickerTime)
        {
            gameObject.SetActive(!gameObject.activeSelf); // Toggle active state
            timer = 0.0f;
        }
    }
}
```

- 10/31 v2
```csharp
using System.Collections.Generic;
using UnityEngine;

public class StageGenerator : MonoBehaviour
{
    public List<GameObject> platformPrefabs;
    public GameObject specialPlatformPrefab;
    public float stageHeight;
    public float minDistance;
    public float threshold;
    public float maxJumpHeight;
    public int difficulty;
    public int specialPlatformCount;
    public int seed;

    private void Awake()
    {
        Random.InitState(seed);
    }

    private void Start()
    {
        minDistance = maxJumpHeight * (difficulty / 10f);
        threshold = minDistance * 0.2f;

        List<GameObject> platforms;

        while (true)
        {
            platforms = GenerateRandomStage();
            
            if (IsStageClearable(platforms))
            {
                break;
            }

            foreach (var platform in platforms)
            {
                Destroy(platform);
            }
        }
    }

    private List<GameObject> GenerateRandomStage()
    {
        List<GameObject> platforms = new List<GameObject>();

        float lastY = 0f;

        int platformCount = (int)(stageHeight / minDistance);

        for (int i = 0; i < platformCount; i++)
        {
            GameObject platformPrefab = platformPrefabs[Random.Range(0, platformPrefabs.Count)];
            GameObject newPlatform = Instantiate(platformPrefab);

            float y = lastY + Random.Range(minDistance, minDistance + threshold);
            newPlatform.transform.position = new Vector2(Random.Range(-8f, 8f), y);
            lastY = y;

            platforms.Add(newPlatform);

            if (platformPrefab == specialPlatformPrefab)
            {
                for (int j = platforms.Count - 2; j >= 0; j--)
                {
                    if (Mathf.Abs(platforms[j].transform.position.y - y) < threshold)
                    {
                        Destroy(platforms[j]);
                        platforms.RemoveAt(j);
                    }
                    else
                    {
                        break;
                    }
                }
            }
        }

        return platforms;
    }

    private bool IsStageClearable(List<GameObject> platforms)
    {
        for (int i = 0; i < platforms.Count - 1; i++)
        {
            if (platforms[i + 1].transform.position.y - platforms[i].transform.position.y > maxJumpHeight)
            {
                return false;
            }
        }

        return true;
    }
}
```

- 10/31 v3
```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class StageGenerator : MonoBehaviour
{
    public GameObject[] normalPlatformPrefabs; // Normal Platform Prefabs
    public GameObject specialPlatformPrefab; // Special Platform Prefab
    public float stageHeight; // Stage Height
    public int difficulty; // Difficulty
    public int seed; // Seed for Random
    public float playerJumpHeight; // Player Jump Height

    private List<GameObject> platforms = new List<GameObject>();

    private void Start()
    {
        Random.InitState(seed); // Initialize Random with Seed
        GenerateStage();
    }

    private void GenerateStage()
    {
        // Clear Previous Stage
        foreach (GameObject platform in platforms)
        {
            Destroy(platform);
        }
        platforms.Clear();

        // Calculate Platform Count and Distance
        int platformCount = Mathf.FloorToInt(stageHeight / (difficulty + 1));
        float platformDistance = stageHeight / platformCount;

        // Generate New Stage
        for (int i = 0; i < platformCount; i++)
        {
            GameObject platformPrefab;
            // Randomly choose to create a special platform or not
            if (Random.value < 1f / difficulty) 
            {
                platformPrefab = specialPlatformPrefab;
                // Make sure the special platform isn't too close to the previous platform
                if (i > 0 && platforms[i-1].transform.position.y < (i * platformDistance - playerJumpHeight))
                {
                    platformPrefab = normalPlatformPrefabs[Random.Range(0, normalPlatformPrefabs.Length)];
                }
            }
            else 
            {
                platformPrefab = normalPlatformPrefabs[Random.Range(0, normalPlatformPrefabs.Length)];
            }

            float yPosition = i * platformDistance;
            Vector3 position = new Vector3(Random.Range(-5, 5), yPosition, 0);
            GameObject platform = Instantiate(platformPrefab, position, Quaternion.identity);
            platforms.Add(platform);
        }

        // Verify Stage
        if (!VerifyStage())
        {
            GenerateStage();
        }
    }

    private bool VerifyStage()
    {
        // Check if the stage can be cleared
        // Sort platforms by y position
        platforms.Sort((a, b) => a.transform.position.y.CompareTo(b.transform.position.y));

        // Check if there is a platform that the player can't reach
        for (int i = 1; i < platforms.Count; i++)
        {
            float distance = platforms[i].transform.position.y - platforms[i - 1].transform.position.y;
            if (distance > playerJumpHeight)
            {
                return false;
            }
        }

        return true;
    }
}
```
